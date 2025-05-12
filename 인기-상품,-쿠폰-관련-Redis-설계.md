## 인기 상품 조회 기능 (3일 기준)

### 🏗️ Redis 설계

- 자료구조: Sorted Set
- Redis Key Pattern: `product:rank:3d:20250510`
- Members of key: `{productId}`

### 🕛 스케줄러 (00:00 실행)

- 최근 3일간 인기 상품 랭킹 생성
- 작업:
  - DB를 통해 상품 통계 데이터 조회
  - `ZADD`로 3일 내 상품별 판매량 저장
  - 판매량이 0인 상품은 제외
  - `EXPIRE`로 TTL 24시간 설정

### 💰 주문 결제 시 상품 판매량 갱신

- 실시간 랭킹 갱신 작업
- 작업:
  - 해당 상품이 이미 ZSet member로 존재하면 score 갱신 → `ZINCRBY`
  - 존재하지 않으면 신규 추가 → `ZADD`

### 📊 인기 상품 조회 기능

- `ZREVRANGE product:rank:3d:20250510 0 4 WITHSCORES`
  - 상품 ID, 판매량 조회
- 상품 ID를 통해 상품 추가 정보를 DB로부터 조회 후 반환

### 🤔 3일이 아닌 다른 기간으로 API 요청을 한다면?

- 요청 시점에 DB 조회 후 캐싱

<br>

## 쿠폰 발급 기능

### 🏗️ Redis 설계

**쿠폰 수량 관리**

- 자료구조: List
- Redis Key Pattern: `coupon:tokens:{couponId}`
- Members of key: `cpn-1`, `cpn-2`, `cpn-3`, ...

**사용자 보유 쿠폰**

- 자료구조: Set
- Redis Key Pattern: `coupon:issued:{couponId}`
- Members of key: `{customerId1}`, `{customerId2}`, `{customerId3}`, ...

### 🆕 신규 쿠폰 생성

- 쿠폰 수량만큼 member 값들을 생성하고 `LPUSH`
  - `LPUSH coupon:tokens:{couponId} cpn-1 cpn-2 cpn-3 ...`

### 🎫 쿠폰 발급

- 쿠폰 발급 여부 확인
  - `SISMEMBER coupon:issued:{couponId} {customerId}`
- 쿠폰 수량 차감
  - `LPOP coupon:tokens:{couponId}`
- 쿠폰 발급 사용자 기록
  - `SADD coupon:issued:{couponId} {customerId}`
