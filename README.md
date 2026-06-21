# 🗺️ GIS Demo — GeoServer + Spring Boot + PostGIS

QGIS의 핵심 기능(레이어 시각화, 공간 검색, 피처 식별)을 직접 구현해보는 학습용 GIS 프로젝트입니다.
지도 데이터를 PostGIS에 저장하고, GeoServer로 WMS/WFS를 발행하며, Spring Boot 백엔드와 Thymeleaf + OpenLayers 프론트로 시각화합니다.

---

## 📌 기술 스택

| 구분 | 기술 |
|---|---|
| 언어 / 런타임 | Java 21 (17 이상) |
| 백엔드 | Spring Boot 3.4.x |
| 영속성 | MyBatis (Mapper + XML) |
| 화면 | Thymeleaf (SSR) + OpenLayers 10 |
| DB | PostgreSQL 16 + PostGIS 3.4 |
| 지도 서버 | GeoServer 2.28.x |
| 공간 라이브러리 | JTS (locationtech) |
| 개발 환경 | Mac M1, IntelliJ |

> **왜 이 조합인가**
> - JPA 대신 **MyBatis**: SQL을 직접 제어해서 PostGIS 함수(`ST_DWithin`, `ST_AsEWKB` 등)를 자유롭게 사용
> - JSP 대신 **Thymeleaf**: EL ↔ JS 템플릿 리터럴 충돌 없이 서버 값을 JS로 깔끔하게 전달
> - WebFlux 대신 **RestClient**(Spring 6.1+): GeoServer 프록시를 동기식으로 단순하게 처리

---

## 🏗️ 시스템 구조

```
[브라우저: Thymeleaf + OpenLayers]
        │  AJAX (/api/**)
        ▼
[Spring Boot :8090] ── 비즈니스 로직 + GeoServer 프록시
        │                         │
        │ MyBatis                 │ RestClient (WMS/WFS)
        ▼                         ▼
[PostGIS :5432] ◄──────── [GeoServer :8080]
   공간 데이터 저장              지도 서비스 발행
```

- **WMS**: 스타일링된 지도 이미지(타일) — 배경/면 시각화에 사용
- **WFS**: 피처 데이터(GeoJSON) — 마커, 속성 조회, 필터 검색에 사용
- **CQL_FILTER**: WMS/WFS 공통 필터 문법

---

## 🚀 처음부터 세팅하기 (Mac M1)

### 1. 사전 도구

```bash
# Homebrew (없으면)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Java 21 (SDKMAN 추천)
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install java 21.0.5-tem

# Docker Desktop
brew install --cask docker
```

### 2. PostGIS (Docker 권장 — 버전 꼬임 방지)

```bash
docker run -d \
  --name postgis \
  -e POSTGRES_USER=gisuser \
  -e POSTGRES_PASSWORD=gispass \
  -e POSTGRES_DB=gis_demo \
  -p 5432:5432 \
  -v ~/postgis_data:/var/lib/postgresql/data \
  postgis/postgis:16-3.4

# 확장 활성화 + 확인
docker exec -it postgis psql -U gisuser -d gis_demo -c "CREATE EXTENSION postgis;"
docker exec -it postgis psql -U gisuser -d gis_demo -c "SELECT PostGIS_Version();"
```

> ⚠️ Homebrew로 PostgreSQL@16 + postgis를 설치하면 control 파일 버전 불일치로
> `extension "postgis" is not available` 에러가 자주 발생함. **Docker 사용을 강력 권장.**

### 3. GeoServer (Docker)

```bash
mkdir -p ~/geoserver_data

docker run -d \
  --name geoserver \
  -p 8080:8080 \
  -e CORS_ENABLED=true \
  -e CORS_ALLOWED_ORIGINS="*" \
  -e SKIP_DEMO_DATA=true \
  -v ~/geoserver_data:/opt/geoserver_data \
  docker.osgeo.org/geoserver:2.28.1
```

- 접속: `http://localhost:8080/geoserver` (초기 계정: `admin` / `geoserver`)
- **첫 작업: 비밀번호 변경**

### 4. (선택) QGIS — 데이터 검증용

```bash
brew install --cask qgis
```

GeoServer에 발행한 레이어를 QGIS에서 WMS/WFS로 불러와 검증하면 디버깅이 쉬움.

---

## 🗃️ DB 스키마

```sql
-- 점: 관심장소(POI)
CREATE TABLE poi (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  category VARCHAR(50),          -- restaurant, cafe, landmark ...
  rating NUMERIC(2,1),
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  geom GEOMETRY(Point, 4326)
);
CREATE INDEX idx_poi_geom ON poi USING GIST(geom);
CREATE INDEX idx_poi_category ON poi(category);

-- 면: 행정구역
CREATE TABLE district (
  id SERIAL PRIMARY KEY,
  sido_nm VARCHAR(50),
  sigungu_nm VARCHAR(50),
  geom GEOMETRY(MultiPolygon, 4326)
);
CREATE INDEX idx_district_geom ON district USING GIST(geom);

-- 선: 도로
CREATE TABLE road (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  road_type VARCHAR(30),         -- highway, primary, residential
  geom GEOMETRY(LineString, 4326)
);
CREATE INDEX idx_road_geom ON road USING GIST(geom);
```

### 테스트 데이터 (예시)

```sql
INSERT INTO poi(name, category, rating, geom) VALUES
('광화문',     'landmark',   4.7, ST_SetSRID(ST_MakePoint(126.9769, 37.5759), 4326)),
('남산타워',   'landmark',   4.6, ST_SetSRID(ST_MakePoint(126.9882, 37.5512), 4326)),
('홍대 A카페', 'cafe',       4.3, ST_SetSRID(ST_MakePoint(126.9236, 37.5566), 4326)),
('을지로 국밥','restaurant', 4.5, ST_SetSRID(ST_MakePoint(126.9912, 37.5660), 4326));
```

> ⚠️ **INSERT 시 반드시 `ST_SetSRID(..., 4326)` 사용.** 빠뜨리면 SRID가 0이 되어
> GeoServer 레이어 발행 때 `latLonBoundingBox 필드가 필요합니다` 에러가 발생함.

---

## 📡 GeoServer 레이어 발행 절차

1. **Workspaces** → Add new → Name: `gisdemo`, URI: `http://gisdemo`, Default 체크
2. **Stores** → Add new → **PostGIS** 선택
   | 항목 | 값 |
   |---|---|
   | host | `host.docker.internal` (Docker→호스트) |
   | port | `5432` |
   | database | `gis_demo` |
   | user / passwd | `gisuser` / `gispass` |
3. **Layers** → Add new → store 선택 → 테이블 옆 **Publish**
4. 각 레이어 편집 화면(Data 탭)에서:
   - **선언된 SRS(Declared SRS)**: `EPSG:4326` 입력
   - **SRS 처리**: `선언된 좌표계 강제 (Force declared)`
   - **원본 경계 상자** → `데이터로부터 계산` 클릭
   - **위경도 경계 상자** → `원본 경계로부터 계산` 클릭 ← **이거 빠뜨리면 발행 에러**
   - 저장

### 발행 확인 (브라우저 직접 호출)

```
# WMS GetMap (이미지가 뜨면 OK)
http://localhost:8080/geoserver/gisdemo/wms?service=WMS&version=1.1.1&request=GetMap&layers=gisdemo:poi&bbox=126.85,37.45,127.10,37.65&width=600&height=600&srs=EPSG:4326&format=image/png

# WFS GetFeature (GeoJSON이 뜨면 OK)
http://localhost:8080/geoserver/gisdemo/wfs?service=WFS&version=2.0.0&request=GetFeature&typeNames=gisdemo:poi&outputFormat=application/json
```

---

## 📦 프로젝트 구조

```
com.example.gisdemo
├── GisdemoApplication.java
├── global
│   ├── config
│   │   ├── MyBatisConfig.java        # TypeHandler 등록
│   │   ├── RestClientConfig.java     # GeoServer 프록시용
│   │   └── WebConfig.java            # CORS
│   ├── handler
│   │   └── PointTypeHandler.java     # ★ JTS Point ↔ PostGIS WKB 변환
│   ├── exception                     # ErrorCode, BusinessException, GlobalExceptionHandler
│   └── common
│       └── GeometryUtil.java         # 좌표 → Point 헬퍼 (경도,위도 순서 검증)
├── poi
│   ├── controller
│   │   ├── PoiViewController.java    # Thymeleaf 화면
│   │   └── PoiApiController.java     # AJAX REST
│   ├── service/PoiService.java
│   ├── mapper/PoiMapper.java         # ★ Mapper 인터페이스
│   ├── domain/Poi.java               # 순수 POJO (JPA 어노테이션 없음)
│   └── dto                           # CreateRequest, SearchCondition, Response
└── geoserver
    ├── controller/GeoProxyController.java
    └── service/GeoProxyService.java

src/main/resources
├── mapper/PoiMapper.xml              # ★ SQL (PostGIS 함수)
├── templates/poi/map.html            # 지도 화면
├── static/js/map.js                  # OpenLayers
├── application.yaml
└── application-local.yaml
```

---

## 🔑 핵심 구현 포인트 (까먹기 쉬운 것들)

### 1. Point TypeHandler — JPA의 hibernate-spatial 대체
MyBatis는 공간 타입을 자동 매핑하지 않으므로 직접 변환해야 함.
- **조회**: SQL에서 `ST_AsEWKB(geom) AS geom`으로 꺼내야 TypeHandler가 WKB를 읽음
- **저장**: `ST_SetSRID(#{geom, typeHandler=...}, 4326)`으로 감싸 SRID 보존

### 2. 좌표 순서 함정
- JTS `Coordinate(x, y)` = **(경도, 위도)** 순서
- 위도를 먼저 넣으면 좌표가 엉뚱한 곳(바다)으로 감
- `GeometryUtil.createPoint(lon, lat)`에서 범위 검증

### 3. 거리 계산은 geography 캐스팅
```sql
ST_DWithin(geom::geography, point::geography, 1000)  -- 미터 단위 정확
```
캐스팅 없이 `geometry`로 하면 도(degree) 단위라 한국 위도에서 왜곡됨.

### 4. XML 이스케이프
KNN 연산자 `<->`, 비교 연산자 `>=`는 XML에서 `&lt;-&gt;`, `&gt;=`로 작성.

---

## 🌐 API 엔드포인트

| Method | Path | 설명 |
|---|---|---|
| GET | `/poi/map` | 지도 화면 (Thymeleaf) |
| POST | `/api/poi` | POI 생성 |
| GET | `/api/poi` | 조건 검색 (category, minRating, 반경) |
| GET | `/api/poi/{id}` | 단건 조회 |
| GET | `/api/poi/nearby` | 반경 내 검색 (거리순) |
| DELETE | `/api/poi/{id}` | 삭제 |
| GET | `/api/geo/wfs/{layer}` | WFS 프록시 (CQL 필터 지원) |
| GET | `/actuator/health` | 헬스체크 (앱 + DB 상태) |

### CQL_FILTER 예시
```
category='cafe' AND rating >= 4.0                          # 속성 필터
DWITHIN(geom, POINT(126.9784 37.5665), 1000, meters)       # 반경 (POINT는 경도 위도)
INTERSECTS(geom, POLYGON((...)))                            # 영역 내
sido_nm='서울특별시' AND sigungu_nm='강남구'                # 행정구역
```

---

## ✅ 동작 검증 순서

1. 앱 기동 → MyBatis Mapper 바인딩 에러 없는지 확인
2. `POST /api/poi` → DB에 SRID 4326으로 저장됐는지: `SELECT ST_SRID(geom) FROM poi;`
3. `GET /api/poi?category=cafe` → JSON에 lon/lat 정상 출력 (TypeHandler 동작 확인)
4. 브라우저 `/poi/map` → 지도에 마커 표시
5. `GET /actuator/health` → `{"status":"UP"}`

---

## 🐛 트러블슈팅 (실제로 겪은 것들)

| 증상 | 원인 | 해결 |
|---|---|---|
| `extension "postgis" is not available` | Homebrew PostgreSQL과 postgis 버전 불일치 | Docker `postgis/postgis:16-3.4` 사용 |
| `latLonBoundingBox 필드가 필요합니다` | 테이블에 데이터 없음 / SRID 0 | 데이터 INSERT 후 "원본 경계로부터 계산" 클릭 |
| GeoServer가 DB 연결 못 함 | Docker → 호스트 통신 | Store host를 `host.docker.internal`로 |
| WFS 결과 비어있음 | SRID 미지정 | `UPDATE poi SET geom = ST_SetSRID(geom, 4326) WHERE ST_SRID(geom)=0;` |
| 마커가 바다에 찍힘 | 위도/경도 순서 바뀜 | JTS는 (경도, 위도) 순서 |

---

## 🎯 구현해볼 QGIS 기능 (로드맵)

- [x] 카테고리/평점 필터 (CQL_FILTER)
- [x] 반경 검색 (ST_DWithin)
- [ ] 피처 식별 — 클릭 시 속성 팝업 (GetFeatureInfo)
- [ ] 공간 조인 — 행정구역 내 POI (ST_Within)
- [ ] KNN — 가장 가까운 N개 (`geom <-> point`)
- [ ] SLD 스타일링 — 카테고리별 색상/아이콘
- [ ] 히트맵 (GeoServer rendering transformation)
- [ ] 클러스터링 (OpenLayers Cluster)
- [ ] 마커 추가/이동/삭제 (REST API)

---

## 📚 참고 좌표계

| EPSG | 설명 |
|---|---|
| 4326 | WGS84 경위도 (저장 기본) |
| 3857 | Web Mercator (웹 지도 타일) |
| 5179 | UTM-K (국토지리정보원) |
| 5186 | 중부원점 TM |

---

## 📝 라이선스

학습용 개인 프로젝트
