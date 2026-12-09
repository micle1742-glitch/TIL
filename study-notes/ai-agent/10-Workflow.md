# AI Agent 10 - Workflow (Plan-and-Execute) 복습

```
목표 → Planner(할 일 목록) → Executor(실제 함수 실행) → Validator(조건 검사)
                                  ↑                          │ 실패
                                  └──── Replanner(retry) ←───┘ (stop이면 종료)
```

## 01 Planner: 목표 → Plan
```python
planner = ChatOpenAI(...).with_structured_output(Plan)
plan = planner.invoke(f"{task_guide}\n[목표]\n{goal}")
```
- `Plan` = goal + tasks(순서) + success_criteria
- tasks는 `Literal["requirements","weather","destination","budget","compose"]`만 가능
- `field_validator`로 **중복 Task 차단**, 없는 이름이면 ValidationError
- 의존 순서: destination(장소) → budget(비용) → compose(초안, 마지막)
- "비용만" 목표 vs "전체 일정" 목표 → 고르는 작업이 달라짐

## 02 Executor_Validator
```python
TASK_HANDLERS = {"destination": execute_destination, "budget": execute_budget, ...}
for task in plan.tasks:
    TASK_HANDLERS[task](request, context)   # 이름 → 실제 함수
```
- Task 이름은 **문자열일 뿐**, 딕셔너리로 실제 함수에 연결
- `context` 딕셔너리 하나를 공유: 앞 작업 결과를 뒤 작업이 읽음
- Validator는 **모델 말이 아니라 코드로** 검사 → `ValidationReport(passed, failed_conditions)`
- State의 `NotRequired` 필드: 시작 땐 없고 노드가 나중에 채움
- 그래프: START → executor → validator → END (실패해도 아직 고칠 경로 없음)

## 03 Replanner: 고치거나 멈추기
```python
class ReplanDecision(BaseModel):
    action: Literal["retry", "stop"]
    reason: str
    plan: Plan | None = None
    # model_validator: retry인데 plan 없으면 에러
```
- 검증 뒤: 통과 or 한도 → END / 실패 + 한도 미만 → replanner
- 재계획 뒤: retry → **executor로** (planner부터 다시 X) / stop → END
- 사례 1 순서 오류 (budget → destination) → retry로 순서 수정 → 통과
- 사례 2 예산 5만원, 3명 최소 75,000원 → 고쳐도 안 됨 → **stop + 이유**
- `max_retries`(업무 한도) ≠ `recursion_limit`(그래프 단계 상한)

## 04 Reservation_Approval: 실행 전 사람 승인 (HITL)
> 노트북 코드 칸이 비어 있어서 LangChain 표준 패턴으로 정리함

```python
agent = create_agent(model, tools=[reserve],
    middleware=[HumanInTheLoopMiddleware(interrupt_on={"reserve": True})],
    checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "r-1"}}
agent.invoke({"messages": [...]}, config)          # 예약 직전 멈춤(interrupt), 목록 비어 있음
agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), config)  # 승인 → 1건 저장
# 거절: {"type": "reject"} → 새 예약 추가 안 됨
```
- 멈춘 상태를 기억해야 이어서 재개 가능 → **checkpointer + 같은 thread_id 필수**
- 되돌릴 수 없는 행동(예약·결제·메일)은 실행 **전**에 멈춘다

> 09-05 Handoff는 "실패하면 사람에게", 10-04 승인은 "실행 전에 사람에게"
