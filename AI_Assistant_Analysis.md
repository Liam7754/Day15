# Bộ Hồ Sơ Phân Tích: AI Assistant Tư vấn Tuyển sinh & Hỗ trợ Sinh viên Đại học

> **Vai trò:** Senior AI Solution Architect & Product Manager  
> **Dự án:** AI Assistant Tư vấn Tuyển sinh và Hỗ trợ Sinh viên  
> **Ngày:** 22/04/2026

---

## Bối cảnh dự án

| Hạng mục | Chi tiết |
|---|---|
| **Sản phẩm** | AI Assistant hỗ trợ tư vấn tuyển sinh, giải đáp học vụ, đồng hành sinh viên mới |
| **Người dùng** | Thí sinh, sinh viên năm nhất, cán bộ tuyển sinh |
| **Dữ liệu** | FAQ tuyển sinh, quy định đào tạo, biểu mẫu, hồ sơ ứng viên |
| **Ràng buộc** | Traffic tăng đột biến theo mùa, nội dung thay đổi theo đợt, dữ liệu cá nhân nhạy cảm trung bình, yêu cầu phản hồi nhanh |

---

## Worksheet 1 — Enterprise Deployment

### Lựa chọn mô hình triển khai: Hybrid Cloud

**Quyết định cuối cùng:** **Hybrid — Core inference trên Azure OpenAI, dữ liệu nhạy cảm lưu On-prem.**

### So sánh các mô hình triển khai

| Tiêu chí | Cloud thuần | On-prem thuần | Hybrid (Khuyến nghị) |
|---|---|---|---|
| Bảo mật hồ sơ thí sinh | Rủi ro nếu vendor không đạt chuẩn | Tối đa, nhưng khó scale | PII ở nội bộ, inference ra ngoài |
| Scale mùa cao điểm | Tốt — auto-scale | Kém — phải dự phòng phần cứng cứng | Tốt — scale phần inference linh hoạt |
| Chi phí đầu tư ban đầu | Thấp (CAPEX thấp) | Cao (CAPEX lớn) | Trung bình — cân bằng CAPEX/OPEX |
| Chi phí vận hành | OPEX theo usage | Thấp sau khi đầu tư | OPEX tỉ lệ traffic thực tế |
| Tuân thủ pháp lý VN | Phụ thuộc vendor | Dễ kiểm soát | Đạt — PII không rời hạ tầng nội bộ |
| Thời gian triển khai | Nhanh | Chậm | Trung bình |

### Lý do chọn Azure OpenAI thay vì OpenAI trực tiếp

Azure OpenAI cam kết:
- Dữ liệu **không được dùng để train model**
- Có thể triển khai trong **region Đông Nam Á** (Singapore), latency thấp
- Đạt tiêu chuẩn **ISO 27001, SOC 2 Type II, HIPAA** — phù hợp môi trường giáo dục công
- SLA uptime 99.9%, có hợp đồng enterprise rõ ràng

### Kiến trúc Hybrid chi tiết

```
┌─────────────────────────────────────────────────────────────┐
│                     ON-PREMISES (Nhà trường)                 │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────┐  │
│  │ Vector Store │  │  SIS Adapter │  │   PostgreSQL DB    │  │
│  │  (Qdrant)   │  │  (FastAPI)   │  │  (Session + Log)   │  │
│  └─────────────┘  └──────────────┘  └────────────────────┘  │
│  ┌─────────────┐  ┌──────────────┐                          │
│  │ Local LLM   │  │ Embedding    │                          │
│  │(Qwen2.5-7B) │  │ Model (bge)  │                          │
│  └─────────────┘  └──────────────┘                          │
└────────────────────────┬────────────────────────────────────┘
                         │ Chỉ prompt + context (không PII raw)
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  AZURE OPENAI (Cloud Inference)              │
│                   GPT-4o / GPT-3.5-turbo                    │
│              Region: Southeast Asia (Singapore)             │
└─────────────────────────────────────────────────────────────┘
```

---

### 3 Ràng buộc Enterprise lớn nhất

#### Ràng buộc 1 — Audit Trail & Truy vết quyết định AI

Mỗi câu trả lời của AI phải gắn với metadata đầy đủ:
- `timestamp` — thời điểm chính xác
- `session_id` — định danh phiên tư vấn
- `knowledge_base_version` — phiên bản tài liệu được dùng tại thời điểm đó
- `model_version` — version LLM đã dùng
- `retrieved_chunks` — đoạn tài liệu nào được dùng để sinh câu trả lời
- `confidence_score` — độ tin cậy của phản hồi

**Tại sao quan trọng:** Khi thí sinh khiếu nại về thông tin sai (ví dụ: AI tư vấn sai điểm chuẩn), nhà trường cần chứng minh AI đã trả lời gì và dựa trên tài liệu nào. Không có audit trail → không thể bảo vệ pháp lý.

**Giải pháp:** ELK Stack (Elasticsearch + Logstash + Kibana) hoặc Azure Monitor. Lưu trữ tối thiểu 3 năm theo quy định.

---

#### Ràng buộc 2 — Tích hợp hệ thống SIS legacy

Hầu hết trường đại học VN dùng hệ thống quản lý sinh viên cũ (Oracle SIS, custom PHP/Java) với API nghèo nàn hoặc không có. AI cần tra cứu thông tin cá nhân hóa: điểm, lịch học, trạng thái hồ sơ, học bổng — theo thời gian thực.

**Thách thức:**
- SIS cũ không có REST API, chỉ có database trực tiếp hoặc SOAP
- Dữ liệu SIS thường denormalized, schema không nhất quán
- Cập nhật SIS không real-time (batch job theo đêm)

**Giải pháp:**
```
SIS Legacy → Integration Middleware (FastAPI) → Cache Layer (Redis, TTL 15–30 phút) → AI Agent
```
Middleware đóng vai trò adapter: che giấu sự phức tạp của SIS cũ, expose API chuẩn REST cho AI agent, cache dữ liệu để giảm tải SIS.

---

#### Ràng buộc 3 — Human-in-the-loop & Kiểm soát nội dung

AI không được tự quyết định các vấn đề có hậu quả pháp lý cao:
- Miễn/giảm học phí
- Xét học bổng đặc biệt
- Thay đổi ngành/chương trình đào tạo
- Giải quyết khiếu nại

**Cơ chế escalation:**
```
Query đầu vào
    │
    ▼
Confidence Score < 0.7?  → YES → Escalate to human
    │ NO
    ▼
High-stakes topic? → YES → Escalate to human
    │ NO
    ▼
AI trả lời + gắn disclaimer
```

Escalation queue hiển thị cho cán bộ trực qua dashboard. SLA: cán bộ phản hồi trong 2 giờ trong giờ hành chính.

---

## Worksheet 2 & 3 — Cost Anatomy & Optimization

### Phân tích Cost Driver

#### Driver lớn nhất: Token Cost (LLM Inference)

Cấu trúc một request điển hình:
```
System prompt (quy chế + hướng dẫn):    ~800  tokens
RAG context (3–5 chunks FAQ):          ~1.500  tokens
User query:                              ~50   tokens
Response:                               ~300   tokens
─────────────────────────────────────────────────────
Tổng/request:                         ~2.650  tokens
```

**Ước tính chi phí mùa cao điểm:**
- Traffic: 30.000 lượt/ngày × 30 ngày = 900.000 requests
- Tổng tokens: 900.000 × 2.650 = ~2,4 tỷ tokens
- Chi phí GPT-4o: ~$15/1M tokens input → **~$36.000/mùa** nếu không tối ưu
- Sau tối ưu (xem bên dưới): **~$8.000–$12.000/mùa**

#### Driver thứ hai (Hidden Cost): Human Review

Đây là chi phí **thường bị bỏ qua hoàn toàn** trong TCO:
- Cán bộ tuyển sinh cần review sample output AI hàng ngày
- Khi quy chế thay đổi, phải verify lại toàn bộ các câu trả lời liên quan
- Ước tính: **1–2 FTE × 40% thời gian** dành cho AI review/correction
- Chi phí: **~$500–$1.000/tháng** (quy ra lương nhân sự VN trung bình)

#### Driver thứ ba: Embedding & Reindex

- Mỗi lần thêm/sửa tài liệu → phải embed lại
- Dùng `text-embedding-3-large` (OpenAI): $0.13/1M tokens
- Knowledge base ~500 tài liệu × 1.000 tokens = 500K tokens/lần reindex
- 20 lần reindex/năm → ~$1.3/năm (nhỏ nếu dùng API, lớn hơn nếu tính compute)
- **Giải pháp:** dùng embedding model self-hosted → $0 token cost

---

### Bảng TCO tổng hợp

| Hạng mục | Chi phí/tháng thường | Chi phí/tháng cao điểm |
|---|---|---|
| Azure OpenAI (trước tối ưu) | $300–$500 | $2.000–$4.000 |
| Azure OpenAI (sau tối ưu) | $120–$200 | $800–$1.500 |
| Compute on-prem (server) | $200–$300 | $200–$300 |
| Redis cache | $50 | $80 |
| Monitoring & Logging | $50 | $100 |
| **Human Review (hidden)** | **$500–$800** | **$700–$1.000** |
| **Tổng TCO (sau tối ưu)** | **~$1.100–$1.500** | **~$1.900–$3.000** |

---

### 3 Chiến lược tối ưu chi phí

#### Chiến lược 1 — Semantic Caching cho FAQ lặp lại

**Nguyên lý:** ~60–70% câu hỏi mùa tuyển sinh là lặp lại với cách diễn đạt khác nhau:
- "Học phí ngành CNTT bao nhiêu?" ≈ "Tôi cần đóng bao nhiêu tiền học ngành IT?"
- "Điểm chuẩn 2025 ngành Kinh tế?" ≈ "Năm nay vào Kinh tế cần bao nhiêu điểm?"

**Cơ chế:**
```
User Query → Embed (local model) → Cosine Similarity vs Cache
    │
    ├── Similarity ≥ 0.92 → Return cached response (0ms LLM cost)
    │
    └── Similarity < 0.92 → Call LLM → Store in cache with embedding
```

**Công nghệ:** Redis + pgvector hoặc Qdrant làm semantic cache store.

**Hiệu quả ước tính:** Giảm **50–65% LLM calls** trong mùa cao điểm. Cache TTL: 24 giờ cho FAQ tĩnh, 1 giờ cho thông tin có thể thay đổi.

---

#### Chiến lược 2 — Model Routing (Tiered LLM)

**Phân loại query 3 tầng:**

| Tier | Loại query | Model | Chi phí tương đối |
|---|---|---|---|
| Tier 1 (Simple) | Câu hỏi đóng, có đáp án cố định trong tài liệu | Qwen2.5-7B (local) | $0 |
| Tier 2 (Standard) | Cần tổng hợp nhiều thông tin, có ngữ cảnh | GPT-3.5-turbo | $0.5/1M tokens |
| Tier 3 (Complex) | Hồ sơ phức tạp, reasoning đa bước, ngôn ngữ nhạy cảm | GPT-4o | $15/1M tokens |

**Classifier:** BERT-based intent classifier, latency < 20ms, huấn luyện trên dataset câu hỏi tuyển sinh nội bộ.

**Phân bố traffic ước tính:** Tier 1: 40%, Tier 2: 40%, Tier 3: 20%.

**Tiết kiệm ước tính:** Giảm **40–60% chi phí inference** so với dùng GPT-4o cho tất cả.

---

#### Chiến lược 3 — Incremental Reindexing & Self-hosted Embedding

**Vấn đề hiện tại:** Mỗi lần cập nhật tài liệu → reindex toàn bộ knowledge base → tốn API cost và thời gian.

**Giải pháp:**
1. **Content hash check:** Chỉ embed documents có nội dung thay đổi (so sánh SHA-256 hash).
2. **Batch update schedule:** Gom cập nhật thành 2 lần/tuần thay vì real-time (trừ thay đổi khẩn cấp).
3. **Self-hosted embedding:** Dùng `bge-m3` hoặc `multilingual-e5-large` chạy on-prem → $0 token cost cho embedding, chỉ tốn compute.
4. **Partial index rebuild:** Chỉ rebuild namespace bị ảnh hưởng trong vector store, không rebuild toàn bộ.

**Hiệu quả:** Giảm embedding cost về ~$0 (dùng local model), giảm reindex time 70–80%.

---

## Worksheet 4 — Scaling & Reliability

### Fallback Architecture — Thiết kế cho mùa tuyển sinh

#### Tổng quan kiến trúc Fallback

```
User Request
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  Tầng 1: API Gateway + Rate Limiter                         │
│  • Giới hạn: 100 req/s global, 5 req/phút/user             │
│  • Queue: RabbitMQ / Azure Service Bus                      │
│  • User nhận ACK ngay: "Đang xử lý..."                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  Tầng 2: Semantic Cache                                     │
│  Cache hit → Return instantly (không tốn LLM)              │
│  Cache miss → Tiếp tục                                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  Tầng 3: Circuit Breaker                                    │
│  Closed (bình thường) → Call LLM Provider                  │
│  Open (quá tải/lỗi)  → Static Fallback + Async Queue       │
│  Half-open           → Test 1 request/30s                  │
└────────────────────────┬────────────────────────────────────┘
                         │
              ┌──────────┴──────────┐
              │                     │
         Provider OK           Provider FAIL
              │                     │
              ▼                     ▼
      ┌──────────────┐    ┌─────────────────────┐
      │ LLM Response │    │ Degraded Mode       │
      │ + Audit Log  │    │ Static FAQ + Queue  │
      └──────────────┘    └─────────────────────┘
```

---

### Circuit Breaker — Thông số kỹ thuật

**Điều kiện mở Circuit (OPEN):**
- Tỷ lệ lỗi > 30% trong cửa sổ 60 giây, **hoặc**
- Latency P95 > 5 giây trong cửa sổ 60 giây, **hoặc**
- Queue depth > 5.000 requests chờ

**Hành động khi OPEN:**
1. Dừng gửi request mới tới primary LLM provider
2. Trả về pre-rendered static response cho top-50 FAQ (đã build sẵn, không cần LLM)
3. Nếu query không match FAQ tĩnh → queue vào async job + thông báo user

**Half-open (kiểm tra phục hồi):**
- Sau 30 giây, thử 1 request thật
- Thành công → đóng circuit, khôi phục bình thường
- Thất bại → mở lại circuit, chờ thêm 60 giây

---

### Multi-provider Failover Chain

**Khi Azure OpenAI gặp sự cố:**

```
Bước 1: Azure OpenAI GPT-4o (Primary)
    ↓ FAIL (timeout 5s hoặc HTTP 5xx)
Bước 2: Azure OpenAI GPT-3.5-turbo, region khác
    ↓ FAIL
Bước 3: Local LLM (Qwen2.5-7B, on-prem)
          Chất lượng thấp hơn nhưng luôn available
    ↓ FAIL (server nội bộ lỗi)
Bước 4: Static FAQ Response (HTML pre-rendered)
          + Thu thập câu hỏi → Async Queue
    ↓ LUÔN AVAILABLE
Bước 5: Email/SMS fulfillment khi provider khôi phục
```

---

### Zero Data Loss — Bảo toàn thông tin thí sinh

**Nguyên tắc:** Dữ liệu thí sinh nhập vào phải được lưu **trước** khi gọi LLM.

**Cơ chế:**
1. **Session persistence:** Mọi input lưu vào PostgreSQL (on-prem) ngay khi nhận — trước bất kỳ LLM call nào.
2. **Retry với exponential backoff:** 3 lần retry, delay 1s → 3s → 9s.
3. **Async fulfillment:** Nếu tất cả provider đều down, câu hỏi vào queue. Khi provider khôi phục → tự động xử lý và gửi kết quả về email thí sinh (email thu thập khi bắt đầu session).
4. **Status page:** Hiển thị trạng thái hệ thống real-time. Minh bạch với thí sinh → giảm tải hotline.

**Cam kết SLA:**
- Uptime: 99.5% trong mùa cao điểm
- Response time P95: < 3 giây (khi hệ thống bình thường)
- Data durability: 100% — không mất câu hỏi nào dù provider down

---

### Xử lý "Response chậm" — Vấn đề quan trọng nhất mùa tuyển sinh

Trong mùa tuyển sinh, phản hồi chậm > 5 giây có thể khiến thí sinh rời đi và không quay lại. Giải pháp:

1. **Streaming response:** Bắt đầu stream kết quả ngay khi LLM generate token đầu tiên (thay vì chờ full response). Thí sinh thấy chữ xuất hiện dần — cảm giác nhanh hơn thực tế.
2. **Optimistic UI:** Hiển thị "AI đang soạn câu trả lời..." với animation ngay khi nhận query — giảm perceived wait time.
3. **Timeout aggressive:** Nếu LLM không trả về token đầu tiên trong 2 giây → switch sang Tier thấp hơn hoặc cache.
4. **Queue position indicator:** Nếu phải queue → hiển thị "Bạn đang ở vị trí #12, ước tính 30 giây" thay vì màn hình trắng.

---

## Kết luận & Hướng Phase 2

### Tóm tắt kiến trúc tổng thể

| Thành phần | Công nghệ | Vị trí |
|---|---|---|
| LLM Inference | Azure OpenAI GPT-4o / GPT-3.5 | Cloud |
| Local LLM Fallback | Qwen2.5-7B | On-prem |
| Vector Store | Qdrant | On-prem |
| Embedding Model | bge-m3 multilingual | On-prem |
| Semantic Cache | Redis + pgvector | On-prem |
| Session & Audit DB | PostgreSQL | On-prem |
| SIS Adapter | FastAPI | On-prem |
| Message Queue | RabbitMQ | On-prem |
| API Gateway | FastAPI + Nginx | On-prem |
| Monitoring | ELK Stack / Azure Monitor | Hybrid |
| Chat Interface | React / Next.js | Cloud CDN |

### Phase 2 — Multi-Agent RAG System

Sau khi Phase 1 ổn định, Phase 2 chuyển sang kiến trúc **Multi-Agent** tận dụng nền tảng FastAPI:

```
Thí sinh / Sinh viên
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│              Orchestrator Agent (Intent Router)             │
│   Phân loại domain → dispatch sang agent phù hợp           │
└──────┬───────────────┬──────────────────┬───────────────────┘
       │               │                  │
       ▼               ▼                  ▼
┌──────────┐   ┌──────────────┐   ┌──────────────┐
│  Agent   │   │    Agent     │   │    Agent     │
│ Tuyển    │   │   Học vụ     │   │  Hành chính  │
│  sinh    │   │              │   │              │
│(điểm    │   │(lịch học,   │   │(giấy tờ,    │
│chuẩn,   │   │đăng ký môn, │   │biểu mẫu,    │
│ngành)   │   │học bổng)    │   │thủ tục)     │
└──────────┘   └──────────────┘   └──────────────┘
```

**Lợi ích Multi-Agent:**
- Mỗi agent có knowledge base riêng → dễ update, kiểm soát chất lượng theo domain
- Scale độc lập: mùa tuyển sinh scale Agent Tuyển sinh, giữa kỳ scale Agent Học vụ
- Onboard domain mới (Thư viện, Ký túc xá) không cần refactor core
- Dễ đo KPI per-agent: accuracy, escalation rate, latency riêng từng domain

**KPI Phase 2:**
- Escalation rate < 10%
- Cache hit rate > 60% trong mùa cao điểm
- Latency P95 < 2 giây
- Human review effort giảm 50% nhờ confidence scoring tự động
- Cost per conversation < $0.02
