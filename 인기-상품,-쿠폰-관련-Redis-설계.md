## 인기 상품 조회 기능 (3일 기준)

### 🕛 스케줄러 (00:00 실행)

- 최근 3일간 인기 상품 랭킹 생성
- **Redis Key Pattern**: `product:rank:3d:20250510`
- **작업**:
  - `ZADD`로 3일 내 상품별 판매량 저장
  - 판매량이 0인 상품은 제외
  - `EXPIRE`로 TTL 24시간 설정

### 💰 주문 결제 시 상품 판매량 갱신

- 실시간 랭킹 갱신 작업
- **작업**:
  - 해당 상품이 이미 ZSet member로 존재하면 score 갱신 → `ZINCRBY`
  - 존재하지 않으면 신규 추가 → `ZADD`

### 📊 인기 상품 조회 기능

```sh
ZREVRANGE product:rank:3d:20250510 0 4 WITHSCORES
```

### 🤔 3일이 아닌 다른 기간으로 API 요청을 한다면?

- 요청 시점에 DB 조회 후 캐싱

<br>
