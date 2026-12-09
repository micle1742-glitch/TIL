# AI Agent 12 - FastAPI 복습

> 실행: `uvicorn main:app --reload` → `/docs`에서 바로 테스트

## 01~02 시작 · 경로/쿼리 파라미터
```python
@app.get("/items/{item_id}")                       # {} = 경로 파라미터
def read_item(item_id: Annotated[int, Path(ge=1)]): ...   # /items/0 → 422

@app.get("/items", response_model=list[ItemResponse])
def list_items(skip: Annotated[int, Query(ge=0)] = 0,
               limit: Annotated[int, Query(ge=1, le=10)] = 3,
               category: str | None = None): ...  # 나머지 인자 = 쿼리
```
- dict 반환하면 자동으로 JSON
- 타입 변환·검증 실패 → 함수 실행 전 **422**

## 03 Request Body
```python
class ItemCreate(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    price: float = Field(gt=0)

@app.put("/items/{item_id}")
def update_item(item_id: int, item: ItemCreate, notify: bool = False): ...
```
- FastAPI가 자리 구분: 경로에 있으면 Path, **BaseModel이면 Body**, 나머지 단순 타입은 Query
- Spring으로 치면 `@PathVariable` / `@RequestBody` / `@RequestParam`

## 04 응답 모양 · 에러
- `response_model=UserResponse` → **선언한 필드만** 나감 (password 숨김)
  - `/unsafe-user`는 password까지 노출, `/safe-user`는 걸러짐
- 없으면 `raise HTTPException(status_code=404, detail="...")`

## 05 REST CRUD: PUT vs PATCH
| | PUT | PATCH |
|---|---|---|
| 뜻 | 전체 교체 | 보낸 것만 수정 |
| 모델 | 모든 필드 필수 | 모든 필드 `None` 기본 |
| 핵심 코드 | `TaskResponse(id=task_id, **request.model_dump())` | `task.model_copy(update=request.model_dump(exclude_unset=True))` |

- `exclude_unset=True`: **안 보낸 필드**는 빼고, **null을 보낸 필드**는 남김 → 둘을 구분할 수 있음
- title/priority/completed에 null 보내면 직접 422

## 06 Spring 연동 (파일 서비스)
```
브라우저 → Spring(8080) ──RestClient(HTTP)──→ FastAPI(8002) → uploads/
```
**FastAPI 쪽**
- 업로드: `file: UploadFile = File()`, `description: str = Form()` (multipart)
- txt/pdf만 (형식+확장자 일치) 아니면 **415**, 1MB 넘으면 **413**
- 저장 이름은 `uuid4()`, 정보는 `{id}.json`으로 따로 저장
- 다운로드 `FileResponse`, 삭제 성공은 본문 없이 **204**
- `UUID(file_id)`로 ID 검사 → 이상한 경로(../) 차단

**Spring 쪽**
- `FastApiFileClient`: `RestClient`로 FastAPI 호출 (파이썬 함수 직접 실행 X, HTTP로)
- snake_case ↔ camelCase: `@JsonAlias("original_name") String originalName`
- 에러 번역: FastAPI가 거절 → `RestClientResponseException` → 그 상태 그대로 / 연결 자체 실패 → `RestClientException` → **503**

> Spring은 사용자·화면·인증 담당, FastAPI는 파일/AI 같은 파이썬 일 담당. 서로 HTTP로만 대화
