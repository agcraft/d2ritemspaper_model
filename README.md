# d2ritemspaper - Model Registry

D2R Items Paper Chrome 확장에서 사용하는 AI 모델 설정 파일.
API 키는 저장하지 않으며, 인증 방식과 모델 메타데이터만 관리한다.

## model.jsonl 구조

JSONL(JSON Lines) 형식으로, **첫 줄은 메타데이터**, 나머지 줄은 모델 설정이다.

### 첫 줄: 메타데이터

```json
{"_meta": true, "version": "1.0.0", "updatedAt": "2026-02-04"}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| `_meta` | boolean | 메타데이터 행 식별 플래그 (항상 `true`) |
| `version` | string | 스키마 버전 (semver) |
| `updatedAt` | string | 마지막 수정일 (YYYY-MM-DD) |

파서는 `_meta` 필드가 있는 줄을 메타데이터로 처리하고, 나머지를 모델 데이터로 파싱한다.

### 모델 필드 명세

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| `id` | string | O | 고유 식별자. `{provider}-{short-name}` 형식 |
| `provider` | string | O | 프로바이더명: `anthropic`, `openai`, `gemini`, `openrouter` |
| `model` | string | O | API 호출 시 전달하는 모델 ID |
| `displayName` | string | O | UI에 표시할 이름 |
| `description` | object | O | 언어별 설명 (아래 참조) |
| `auth` | object | O | 인증 설정 (아래 참조) |
| `endpoint` | string | O | API 엔드포인트 URL |
| `tags` | string[] | O | 용도 태그: `item-recognition`, `price-analysis` |
| `enabled` | boolean | O | 활성화 여부 |

### description 객체

| 필드 | 타입 | 설명 |
|------|------|------|
| `description.en` | string | 영어 설명 (기본 언어) |
| `description.ko` | string | 한국어 설명 |

기본 언어는 `en`이며, 해당 언어 키가 없으면 빈 문자열로 처리한다.

### auth 객체

| 필드 | 타입 | 조건 | 설명 |
|------|------|------|------|
| `auth.type` | string | 항상 필수 | `bearer`, `custom-header`, `query-param` 중 하나 |
| `auth.headerName` | string | `type`이 `custom-header`일 때 | 키를 전달할 헤더 이름 |
| `auth.paramName` | string | `type`이 `query-param`일 때 | 키를 전달할 쿼리 파라미터 이름 |
| `auth.extraHeaders` | object | 선택 | 추가 필수 헤더 (key-value) |

### auth.type별 인증 방식

| type | 동작 | 사용 프로바이더 |
|------|------|----------------|
| `bearer` | `Authorization: Bearer {key}` 헤더 | OpenAI, Gemini (OpenAI 호환), OpenRouter |
| `custom-header` | 지정한 헤더명에 키 전달 | Anthropic (`x-api-key`) |

### 예시 (한 줄)

```json
{
  "id": "openai-gpt-4o",
  "provider": "openai",
  "model": "gpt-4o",
  "displayName": "GPT-4o",
  "description": { "en": "OpenAI's flagship multimodal model", "ko": "OpenAI의 주력 멀티모달 모델" },
  "auth": { "type": "bearer" },
  "endpoint": "https://api.openai.com/v1/chat/completions",
  "tags": ["item-recognition"],
  "enabled": true
}
```

## 등록된 모델

| Provider | 모델 | auth.type | 태그 |
|----------|------|-----------|------|
| Anthropic | Claude Sonnet 4, Claude 3.5 Haiku | `custom-header` | item-recognition |
| OpenAI | GPT-4o, GPT-4o Mini | `bearer` | item-recognition |
| Gemini | 2.0 Flash, 2.0 Flash Lite | `bearer` | item-recognition |
| OpenRouter | Free Models Router (`openrouter/free`) | `bearer` | item-recognition, price-analysis |
