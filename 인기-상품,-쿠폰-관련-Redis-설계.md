## 인기 상품 조회 기능 (3일 기준)

### 🏗️ Redis 설계

**당일 인기 상품 (실시간성)**

- 자료구조: Sorted Sets
- Redis Key Pattern: `product:rank:1d:20250510`
- Members of key: `{productId}`
- TTL: 3분

**기간별 인기 상품 (3일, 7일)**

- 자료구조: Sorted Sets
- Redis Key Pattern: `product:rank:%d:20250510`
- Members of key: `{productId}`
- TTL: 25시간
- 3일 및 7일 단위 인기 상품 랭킹을 저장

**날짜별 인기 상품**

- 자료구조: Sorted Sets
- Redis Key Pattern: `product:sales:20250510`
- Members of key: `{productId}`
- TTL: 8일

### 📅 스케줄러 (00:00 실행)

```sh
ZUNIONSTORE product:rank:3d:20250513 3 \
  product:sales:20250510 \
  product:sales:20250511 \
  product:sales:20250512
```

```sh
EXPIREAT product:rank:3d:20250512 {today-midnight}
```

```sh
ZREVRANGE product:rank:3d:20250510 0 4 WITHSCORES
```

- 마지막 조회 후 캐시 저장 (TTL 24h)

### 💰 주문 결제 시 상품 판매량 갱신

- DB `statistic` 테이블에 데이터 저장
- 비동기 방식으로 `ZINCRBY product:sales:{today} {salesCount} {productId}`
  - `@TransactionalEventListener` 활용

### 🤔 3일이 아닌 다른 기간으로 API 요청을 한다면?

1. 요청된 날짜 범위 내의 `product:sales:{yyyyMMdd}` 키 존재 여부 확인
2. 모든 키가 Redis에 존재할 경우 → `ZUNIONSTORE`로 조합하여 캐싱
   - 생성된 키: `product:rank:{N}d:{yyyyMMdd}`
   - TTL은 자정까지(`EXPIREAT`)
3. 일부 키가 없을 경우 → DB에서 직접 통계 조회
   - Redis는 사용하지 않고 기존 DB 로직 그대로 처리

### 🤔 상품 랭킹 중에 동일한 판매량이 존재한다면?

- 처리 방식: 판매량이 동일한 상품은 최신 상품 순으로 정렬 (신상품 노출 전략)
- 근거:
  - 설계상 어차피 인기 상품 ID들을 통해 상품 부가 정보를 조회하는 로직이 존재
  - 그러므로 Redis 자료구조 확장이나 부가 로직 없이 구현할 수 있음

<br>

## 쿠폰 발급 기능

### 🏗️ Redis 설계

**쿠폰 수량 관리**

- 자료구조: Strings
- Redis Key Pattern: `coupon:stock:{couponId}`
- Values: 남은 수량
- TTL: 쿠폰 만료 날짜

**사용자 보유 쿠폰**

- 자료구조: Sets
- Redis Key Pattern: `coupon:issued:{couponId}`
- Members of key: `{customerId1}`, `{customerId2}`, `{customerId3}`, ...
- TTL: 쿠폰 만료 날짜

### 🆕 신규 쿠폰 생성

- DB에서 쿠폰 생성 로직 수행
- Redis에서 쿠폰 총 수량을 String 값으로 초기화
  - `SET coupon:stock:{couponId} 100`

### 🎫 쿠폰 발급

1. 쿠폰 발급 여부 확인  
   - `SISMEMBER coupon:issued:{couponId} {customerId}`
2. 쿠폰 수량 차감
   - `DECR coupon:stock:{couponId}`  
3. 쿠폰 발급 사용자 기록  
   - `SADD coupon:issued:{couponId} {customerId}`
4. DB 동기화
   - `coupon` 및 `customer_coupon` 테이블에도 반영
   - Redis 작업 이후 동기 방식으로 진행

❗ 원자성보장을 위한 Lua Script 작성 필요