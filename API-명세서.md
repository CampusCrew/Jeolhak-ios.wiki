# 🧻 절약학개론 API 명세서

## API 목록

### `POST /stores`

사용자가 입력한 상호명과 주소를 바탕으로 매장을 등록하고, 주소를 위도/경도로 변환하여 DB에 저장합니다.

**성공 응답 (JSON)**
```json
{
  "message": "가게 등록 성공"
}
```

**중복된 가게가 있을 경우**
```json
{
  "message": "중복된 가게가 있습니다."
}
```

**서버 오류 발생 시**
```json
{
  "message": "서버 오류가 발생했습니다."
}
```

---

### `GET /stores`

사용자의 위치를 기반으로 반경 300m 이내의 모든 할인 매장 리스트를 출력합니다.

**응답 필드 설명**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `status` | String | 요청 성공 여부 (`"success"` 또는 `"error"`) |
| `data` | Array | 가게 정보 목록 |
| `data[].name` | String | 가게 이름 |
| `data[].address` | String | 가게 주소 |
| `data[].latitude` | double | 위도 |
| `data[].longitude` | double | 경도 |
| `data[].category` | String | 가게 카테고리 |
| `data[].description` | String | 가게 상세 설명 |
| `data[].major` | String | 할인 대상 (학과) |
| `data[].department` | String | 할인 대상 (단과대) |
| `data[].imageURL` | String | 가게 대표 이미지 URL 경로 |
| `timestamp` | String | 응답 생성 시각 (KST 기준, `yyyy-MM-dd HH:mm:ss` 형식) |

---

## 초기 기획 단계 API 설계 (참고용)

기획 초기 단계에서 논의되었던 API 라우팅 구조입니다. 이후 실제 구현에서는 위의 `/stores` 기준으로 정리되었습니다.

### 가게 정보 API

| 기능 | Method | URL | 설명 |
| --- | --- | --- | --- |
| 전체 할인 가게 조회 | GET | `/api/shops` | 지도에서 표시할 모든 할인 가게 조회 |
| 특정 지역 할인 가게 조회 | GET | `/api/shops?location=서울` | 지역 기준으로 할인 매장 필터링 |
| 특정 가게 상세 조회 | GET | `/api/shops/{shopId}` | 특정 가게의 상세 할인 정보 조회 |

### 검색 및 필터 API

| 기능 | Method | URL | 설명 |
| --- | --- | --- | --- |
| 가게명 검색 | GET | `/api/shops/search?query=스타벅스` | 특정 가게명 검색 |
| 할인 유형 필터 | GET | `/api/shops/filter?type=대학생` | 할인 유형별 검색 (대학생 / 단과대 / 학과별) |

### 할인 정보 등록 API

| 기능 | Method | URL | 설명 |
| --- | --- | --- | --- |
| 할인 정보 등록 | POST | `/api/shops` | 새로운 할인 정보 등록 |
| 할인 이미지 업로드 | POST | `/api/shops/{shopId}/upload` | 할인 정보와 함께 사진 업로드 |

### 위치 기반 조회 API

| 기능 | Method | URL | 설명 |
| --- | --- | --- | --- |
| 현재 위치 기반 할인 정보 조회 | GET | `/api/shops/nearby?lat=37.56&lng=126.97` | 사용자의 GPS 위치 기준 할인 정보 제공 |

---

## Spring Boot 프로젝트 구성 정보

- **Project SDK** : Java 17
- **Packaging** : Jar
- **Language** : Java
- **Spring Boot 버전** : 3.4.3
- **Group** : `com.jeolhak`
- **Artifact** : `jeol-hak`

**의존성(Dependencies)**
- Spring Web → REST API 개발
- Spring Data JPA → DB 연결 및 ORM
- MySQL Driver → RDBMS 연동
- Lombok → 코드 간결화

전체 통신 흐름 : `iOS / Android → API 요청 → Spring Boot Server → MySQL DB`
