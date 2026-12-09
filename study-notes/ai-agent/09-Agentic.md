# AI Agent 09 - Agentic 복습

## 01 Tools_And_Calling: Workflow vs Agent
- **Workflow**: 개발자가 `if`로 할 일을 정함 (키워드 있으면 검색, 예산이면 계산)
- **Agent**: 모델이 "이 도구 이 인자로 써줘" **요청** → 프로그램이 **실행** → 결과를 다시 모델에게

**Tool 계약 = 입력 스키마(Pydantic) + 함수**
```python
class BudgetInput(BaseModel):
    travelers: int = Field(description="여행 인원수")
    ...
@tool(args_schema=BudgetInput)
def estimate_day_budget(travelers: int, ticket_price: int, meal_budget: int) -> int:
    """인원수와 1인 비용으로 하루 예산 계산"""   # ← 이 설명을 모델이 읽음
    return calculate_day_budget(...)
```
- 오류 두 종류
  - 필수값 빠짐 → 함수 실행 **전** `ValidationError` (스키마 담당)
  - 인원 0 → 스키마 통과, 함수 안에서 `ValueError` (업무 규칙 담당)
- `tool.invoke({...})`는 그냥 함수 실행. 모델 호출 아님

**에이전트 실행과 기록 읽기**
```python
agent = create_agent(model=model, tools=[...], system_prompt="...")
result = agent.invoke({"messages": [...]}, config={"recursion_limit": 12})
```
- `AIMessage.tool_calls` = 요청 (name, args, **id**)
- `ToolMessage` = 실행 결과, `tool_call_id`로 요청과 짝
- 도구 이름 비교 PASS ≠ 인자·결과·답변까지 맞음

## 02 ReAct: 결과 보고 다음 행동 고르기
- ReAct = **생각(Reason) + 행동(Act)** 반복. Action → Observation → 다시 판단
- 예: `strict` 검색 실패(`NOT_FOUND | retry_hint=...`) → 모델이 힌트 읽고 `broad`로 재검색 → `FOUND`
- 그래프 직접 조립
```python
model_with_tools = model.bind_tools(tools, parallel_tool_calls=False)
builder.add_node("agent", call_model)        # MessagesState 사용
builder.add_node("tools", ToolNode(tools))
builder.add_conditional_edges("agent", tools_condition)  # 요청 있으면 tools, 없으면 END
builder.add_edge("tools", "agent")           # 순환!
```
- `parallel_tool_calls=False`: **한 응답에** 여러 도구 동시 요청 금지. 다음 턴 재요청은 가능
- 정보 부족(입장료 없음)이면 도구 안 부르고 되묻는 게 정답

> `create_agent`가 내부에서 하는 일 = 이 agent ↔ tools 루프

## 03 Agent_Memory: 대화 조건을 다음 도구 인자로
```python
agent = create_agent(model, tools=[recommend_destination], checkpointer=InMemorySaver())
same_thread = {"configurable": {"thread_id": "student-1"}}
```
- 1턴 "수진, 아이, 20만원" → 2턴 "추천해줘" → 도구 인자에 `200000` 들어감
- "15만원으로 바꿀게" → 다시 추천 → 인자 `150000`, 후보 3개 → 2개
- 예전 문장은 **삭제 안 됨, 새 문장이 추가**될 뿐. 모델이 최신 걸 골라 씀
- `agent.get_state(same_thread).values["messages"]`로 저장 기록 확인

> thread_id = 대화방. 같은 방이라 기억이 이어진 것

## 05 Safety_Rules: 재시도 · Fallback · Handoff
| 결과 | 행동 |
|---|---|
| FOUND | 성공 종료 |
| NOT_FOUND, TIMEOUT + 횟수 남음 | 재시도 |
| 횟수 다 씀 | **Fallback** (대체 안내 후 종료) |
| AUTH_ERROR | **Handoff** (재시도 없이 담당자에게) |

```python
def route_after_search(state) -> Literal[...]:
    if result == "FOUND": return "finalize_success"
    if result in NON_RETRYABLE_RESULTS: return "finalize_handoff"   # 먼저 검사!
    if result in RETRYABLE_RESULTS and state["attempts"] < state["max_attempts"]:
        return "search_destination"
    return "finalize_fallback"
```
- 라우터는 상태를 바꾸지 않고 **다음 노드 이름만** 반환
- 종료 엣지 없는 그래프 → `recursion_limit`이 마지막 안전망 (`GraphRecursionError`)

## 06 Agent_Guard: 진짜 모델에 안전장치 붙이기
```
START → agent → (route_after_agent) → tools → guard → (route_after_guard) → agent / handoff / fallback
```
- `guard_tool_result`: 최신 ToolMessage 읽고 `attempts+1`, `latest_result` 기록
- 검사 위치 두 곳
  - **실행 전** `route_after_agent`: 한도 넘음/이미 FOUND/동시 요청 2개 이상이면 막음
  - **실행 후** `guard` + `route_after_guard`: 결과·횟수 보고 다음 경로
- FOUND 뒤엔 `tool_choice="none"` 모델로 답만 쓰게 함
- 핵심: **재시도 횟수는 프롬프트가 아니라 State와 Edge가 강제**한다
