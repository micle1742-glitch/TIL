# AI Agent 11 - LangSmith 복습

## 11 LangSmith: 기록하고 채점하기

**① Trace (실행 기록)**
```python
@traceable(name="d-travel-workflow")
def run_workflow(inputs, version="fixed"): ...

with tracing_context(enabled=True, client=client, project_name=project):
    plan_trip("비")
client.flush()   # 끝나기 전에 전송 대기분 보내기
```
- `.env`: `LANGSMITH_API_KEY`, 수업 별칭 → 프로젝트 이름 `travel-workflow-별칭`
- `enabled=False`면 로컬만 실행 (기본은 `--run` 없으면 안 보냄)
- LangGraph는 노드별 입력/출력이 자동으로 trace에 찍힘 (04b)

**② 실패 두 종류 구분 (03)**
- 검증 실패: 끝까지 실행됨, `validation.passed=False`
- 실행 예외: 중간에 `ValueError`로 터짐, 결과 자체가 없음

**③ 버그와 수정 (04a)**
- baseline: 장소 검색을 건너뜀 → 빈 후보로 비용 계산 → 실패
- fixed: 검색 추가 → 통과

**④ Dataset + 평가 (05, 06)**
```python
client.evaluate(baseline_target, data=dataset_name,
                evaluators=[workflow_evaluator], experiment_prefix="workflow-baseline")
```
- Dataset = inputs + **기대값**(`expected_pass`, `expected_failure_keyword`)
- evaluator 점수(0/1) = "워크플로가 성공했나"가 **아니라** "기대와 일치했나"
- 예산 5만원 사례: 거절이 정답. 단, **"예산 초과" 이유로** 거절해야 1점. Task 누락으로 실패하면 0점
- 같은 Dataset으로 baseline vs fixed 실험 비교
