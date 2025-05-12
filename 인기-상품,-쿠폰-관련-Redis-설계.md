## 인기 상품 조회 기능 (3일 기준)

### 🏗️ Redis 설계

**3일 간 인기 상품**

- 자료구조: Sorted Sets
- Redis Key Pattern: `product:rank:3d:20250510`
- Members of key: `{productId}`
- TTL: 4일

**날짜별 인기 상품**

- 자료구조: Sorted Sets
- Redis Key Pattern: `product:sales:20250510`
- Members of key: `{productId}`
- TTL: 1일

### 📅 스케줄러 (00:00 실행)

- `ZUNIONSTORE product:rank:3d:20250512 3 product:sales:20250510 product:sales:20250511 product:sales:20250512`
- `EXPIREAT product:rank:3d:20250512 오늘-자정`

### 💰 주문 결제 시 상품 판매량 갱신

- `ZINCRBY product:sales:{today} {salesCount} {productId}`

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

- 자료구조: Strings
- Redis Key Pattern: `coupon:stock:{couponId}`
- Values: 남은 수량

**사용자 보유 쿠폰**

- 자료구조: Set
- Redis Key Pattern: `coupon:issued:{couponId}`
- Members of key: `{customerId1}`, `{customerId2}`, `{customerId3}`, ...

### 🆕 신규 쿠폰 생성

- 쿠폰 총 수량을 Redis `String` 값으로 초기화
  - `SET coupon:stock:{couponId} 100`

### 🎫 쿠폰 발급

1. 쿠폰 발급 여부 확인  
   - `SISMEMBER coupon:issued:{couponId} {customerId}`

2. 쿠폰 수량 차감 (조건부 DECR 필요)  
   - `DECR coupon:stock:{couponId}`  

3. 쿠폰 발급 사용자 기록  
   - `SADD coupon:issued:{couponId} {customerId}`

❗ 원자성보장을 위한 Lua Script 작성 필요