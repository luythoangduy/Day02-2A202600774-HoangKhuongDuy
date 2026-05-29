# 01 — Individual Problem Scan

## Phase 1 — Scan rộng 10 problems

| # | Lăng kính | Problem quan sát được | Ai đang đau? | Dấu hiệu thật |
|---:|---|---|---|---|
| 1 | Tốn thời gian | Đọc 20-50 paper để hiểu landscape của một topic mới | AI researcher, PhD student | Mất 2-5 ngày chỉ để có overview |
| 2 | Tốn thời gian | Tóm tắt paper thủ công: contribution, method, limitation, dataset, metric | Researcher | 30-60 phút/paper nếu đọc kỹ |
| 3 | AI có thể tốt hơn | Khó xác định paper nào thật sự liên quan đến research question hiện tại | Researcher | Đọc nhiều paper nhưng chỉ vài paper dùng được |
| 4 | AI có thể tốt hơn | Khó tìm research gap từ nhiều paper có claim/method tương tự nhau | Researcher, PhD student | Gap viết ra còn chung chung, dễ bị supervisor hỏi lại |
| 5 | Lặp lại | So sánh method/dataset/metric giữa các paper bằng bảng thủ công | Researcher | Copy thông tin từ PDF sang Sheets/Notion nhiều lần |
| 6 | Pain từ người khác | Supervisor hỏi “novelty là gì?” nhưng idea chưa được đối chiếu đủ literature | Researcher, supervisor | Bị yêu cầu đọc thêm hoặc làm lại positioning |
| 7 | Tốn thời gian | Chuyển một ý tưởng mơ hồ thành thiết kế mô hình cụ thể | Researcher | Mất nhiều vòng brainstorm trước khi rõ architecture/loss/training pipeline |
| 8 | AI có thể tốt hơn | Khó phát hiện experiment plan còn thiếu baseline, ablation hoặc metric | Researcher | Chạy xong mới nhận ra thiếu thí nghiệm quan trọng |
| 9 | Tốn thời gian | Debug kết quả experiment: không rõ lỗi đến từ code, data, model hay hypothesis | Researcher | Mất nhiều ngày để isolate nguyên nhân |
| 10 | Lặp lại | Viết weekly progress update từ paper đã đọc, experiment đã chạy, kết quả và next step | Researcher, supervisor | 30-60 phút/tuần |

## Phase 2 — Top 3

| Rank | Problem | Vì sao chọn | Điều còn chưa chắc |
|---:|---|---|---|
| 1 | Literature Review Wiki by Keyword | Pain sâu hơn việc tóm tắt paper: researcher cần tổ chức tri thức theo keyword/concept để nhìn thấy connection, contradiction và research gap. Có thể làm MVP bằng LLM + paper corpus + citation về paper gốc. | Chất lượng keyword/gap có đủ sâu cho researcher hay chỉ ở mức đọc lướt. |
| 2 | So sánh method/dataset/metric giữa các paper bằng bảng thủ công | Output có format rõ: comparison table. Có thể bắt đầu bằng việc extract thông tin từ nhiều paper rồi chuẩn hóa thành bảng. | Paper viết không đồng nhất; metric/dataset/baseline có thể bị hiểu sai nếu chỉ đọc tự động. |
| 3 | Viết weekly progress update từ paper đã đọc, experiment đã chạy, kết quả và next step | Dữ liệu thường đã có trong notes, logs, WandB, Notion, GitHub. Format update lặp lại và giá trị tiết kiệm thời gian rõ. | Cần tích hợp nhiều nguồn dữ liệu; nếu không có dữ liệu sạch thì AI chỉ viết chung chung. |

## Problem Card #1 — Literature Review Wiki by Keyword

**Problem 1 câu:**  
AI researcher mất nhiều thời gian đọc và tổng hợp nhiều paper theo từng paper riêng lẻ, trong khi việc brainstorm ý tưởng cần một “wiki tri thức” được tổ chức theo keyword/concept để dễ nhìn thấy connection, gap và hướng nghiên cứu mới.

**Actor:**  
AI researcher / PhD student / research intern đang bắt đầu một research topic mới hoặc đang tìm research gap từ một nhóm paper liên quan.

**Thời điểm / bối cảnh:**  
Khi researcher bắt đầu literature review cho một topic như Efficient fine-tuning for LLM, Multimodal reasoning, Retrieval-augmented generation, Continual learning hoặc Long-context evaluation. Researcher thường có 20-50 paper nhưng chưa biết nên gom kiến thức theo trục nào để tìm gap.

**Current workflow 7 bước:**

1. Tìm paper trên Google Scholar, arXiv, Semantic Scholar, Papers with Code.
2. Mở từng paper và đọc abstract/introduction/method/experiment.
3. Ghi chú từng paper vào Notion/Docs.
4. Tóm tắt paper theo format: problem, method, contribution, limitation.
5. Tạo bảng so sánh thủ công giữa các paper.
6. Cố gắng nhìn ra pattern, keyword, gap, contradiction.
7. Brainstorm idea mới dựa trên ghi chú rời rạc.

**Bottleneck:**  
Bước 4-6. Tóm tắt theo từng paper khiến tri thức bị “đóng gói theo paper”, không theo concept. Researcher khó thấy keyword/concept liên kết với nhau thế nào, paper nào cùng nói về một keyword, keyword nào thiếu experiment, keyword nào có contradiction.

**Impact:**  
Researcher mất 2-5 ngày để có overview topic. Ghi chú nhiều nhưng khó brainstorm vì thông tin phân tán theo paper. Research gap dễ bị viết chung chung, ví dụ “Existing methods are limited in scalability” thay vì một gap cụ thể có thể follow-up.

**Success metric:**

- Giảm thời gian từ lúc có 20-50 paper đến lúc tạo được research map ban đầu từ 2-5 ngày xuống dưới 1 ngày.
- Số keyword/concept được extract chính xác từ paper.
- Số cluster research direction có thể dùng để brainstorm.
- Số research gap candidate được tạo ra.
- Tỷ lệ gap được researcher đánh giá là “có thể follow-up”.
- Giảm số lần phải đọc lại paper chỉ để nhớ paper đó nói gì.

**Non-AI alternative:**  
Notion database, Zotero tag, spreadsheet comparison table, manual mind map hoặc literature matrix. Các cách này vẫn yêu cầu researcher tự đọc, tự tag, tự gom nhóm và tự phát hiện connection giữa concepts.

**AI hypothesis:**  
AI không chỉ tóm tắt từng paper, mà tạo một LLM Wiki cho cả corpus paper. Thay vì tổ chức theo từng paper, hệ thống tổ chức sparse theo keyword/concept/research dimension:

```text
Keyword X → paper nào nhắc đến, claim gì, method nào dùng, limitation gì, gap gì
Keyword Y → liên quan đến dataset nào, benchmark nào, failure case nào
Keyword Z → đang có contradiction giữa paper nào
```

**Quick gut:**  
Workflow + Knowledge organization. Pain không chỉ là “đọc paper lâu”, mà là tri thức sau khi đọc không được tổ chức theo cách hỗ trợ ideation.

### Draft workflow #1

```text
CURRENT STATE — 2-5 ngày

[1 Thu thập 20-50 paper: 2-4h]
→ [2 Đọc từng paper: 1-3 ngày]
→ [3 Ghi chú theo từng paper: 4-8h]
→ [4 Tạo bảng/manual tags: 2-4h]
→ [5 Tìm pattern/gap thủ công: 4-8h]  <-- bottleneck
→ [6 Brainstorm idea: không ổn định]

FUTURE STATE — dưới 1 ngày

[1 Upload/import paper list: 10']
→ [2 AI extract keyword/concept: 10']
→ [3 AI tạo LLM Wiki theo keyword: 20']
→ [4 AI map paper ↔ keyword ↔ claim ↔ limitation: 20']
→ [5 AI gợi ý research gap/idea direction: 20']
→ [6 Researcher review + refine: 2-4h]  <-- human boundary

Fallback:
AI extract keyword sai hoặc quá generic
→ Researcher chỉnh keyword seed
→ AI regenerate wiki theo keyword mới
→ Researcher pin keyword quan trọng
→ Hệ thống chỉ dùng claim có citation về paper gốc
```

## Problem Card #2 — Comparison Table for Papers

**Problem 1 câu:**  
Researcher mất nhiều thời gian tạo bảng so sánh method/dataset/metric giữa các paper vì phải đọc từng paper, copy thông tin thủ công và chuẩn hóa lại các trường không đồng nhất.

**Actor:**  
Researcher / PhD student đang làm literature review hoặc chuẩn bị related work.

**Current workflow:**

1. Chọn nhóm paper liên quan.
2. Mở từng PDF và tìm phần method, experiment, dataset, metric.
3. Copy thông tin sang Sheets/Notion.
4. Chuẩn hóa tên dataset, metric, baseline.
5. So sánh và tìm điểm khác biệt.
6. Dùng bảng để viết related work hoặc chọn baseline cho experiment.

**Bottleneck:**  
Bước 2-4. Paper viết không đồng nhất, cùng một ý nhưng tên gọi khác nhau, khiến việc extract và chuẩn hóa thủ công dễ sai.

**Impact:**  
Mất nhiều giờ cho một bảng literature matrix; dễ bỏ sót baseline hoặc hiểu sai metric nếu đọc lướt.

**Success metric:**  
Giảm thời gian tạo bảng comparison cho 10-20 paper từ nhiều giờ xuống dưới 1 giờ; trên 80% ô trong bảng được researcher giữ nguyên hoặc chỉ sửa nhẹ.

**Non-AI alternative:**  
Spreadsheet template + manual copy. Cách này rõ ràng nhưng vẫn tốn công đọc và chuẩn hóa.

**AI hypothesis:**  
AI extract thông tin có citation về paper gốc, sau đó researcher kiểm tra các ô quan trọng như dataset, metric, baseline.

**Quick gut:**  
Workflow.

### Draft workflow #2

```text
CURRENT STATE — 4-8h cho 10-20 paper

[1 Chọn paper]
→ [2 Đọc từng paper]
→ [3 Tìm method/dataset/metric]
→ [4 Copy sang bảng]  <-- bottleneck
→ [5 Chuẩn hóa thuật ngữ]
→ [6 Review bảng]

FUTURE STATE — dưới 1h

[1 Upload paper list]
→ [2 AI extract fields theo schema]
→ [3 AI tạo comparison table kèm citation]
→ [4 Researcher review ô confidence thấp]
→ [5 Export sang Sheets/Notion]

Fallback: field nào thiếu citation hoặc confidence thấp thì để trống, không tự bịa.
```

## Problem Card #3 — Weekly Research Progress Update

**Problem 1 câu:**  
Researcher mất 30-60 phút/tuần để viết weekly progress update từ paper đã đọc, experiment đã chạy, kết quả và next step, dù format lặp lại và thông tin thường đã nằm rải rác trong notes/logs.

**Actor:**  
Researcher / research intern cần gửi update cho supervisor hoặc nhóm nghiên cứu.

**Current workflow:**

1. Mở notes paper trong tuần.
2. Mở experiment log/WandB/GitHub.
3. Tìm kết quả chính, lỗi, next step.
4. Viết update theo format riêng.
5. Chỉnh lại tone, ngắn gọn hóa.
6. Gửi cho supervisor/team.

**Bottleneck:**  
Bước 1-4. Thông tin rải rác, researcher phải tự gom lại và biến thành narrative dễ đọc.

**Impact:**  
30-60 phút/tuần; nếu viết vội thì update chung chung, supervisor khó biết cần feedback vào đâu.

**Success metric:**  
Giảm thời gian viết update xuống dưới 15 phút/tuần; supervisor hỏi lại ít hơn hoặc feedback cụ thể hơn.

**Non-AI alternative:**  
Template cố định cho weekly update. Giúp chuẩn hóa format nhưng không tự gom thông tin từ notes/logs.

**AI hypothesis:**  
AI draft update từ notes/logs được cung cấp, nhưng researcher vẫn review vì update phản ánh tiến độ và cam kết cá nhân.

**Quick gut:**  
Workflow, có thể bắt đầu bằng bán thủ công.

### Draft workflow #3

```text
CURRENT STATE — 30-60 phút/tuần

[1 Mở notes paper]
→ [2 Mở experiment logs]
→ [3 Tìm kết quả/issue/next step]
→ [4 Viết narrative update]  <-- bottleneck
→ [5 Edit + gửi]

FUTURE STATE — dưới 15 phút/tuần

[1 Paste/link notes + logs]
→ [2 AI cấu trúc thành Done / Learned / Blocked / Next]
→ [3 AI draft update]
→ [4 Researcher review + sửa cam kết]
→ [5 Gửi]

Fallback: nếu input thiếu hoặc log rối, AI chỉ tạo outline câu hỏi cần điền, không viết như đã biết chắc.
```

## Card muốn pitch nhất

**Card tôi muốn pitch nhất:** Literature Review Wiki by Keyword.

**Vì sao:**  
Bài này chạm vào pain sâu hơn tóm tắt từng paper. Giá trị chính không chỉ là tiết kiệm thời gian đọc, mà là giúp researcher chuyển từ ghi chú rời rạc sang bản đồ concept để nhìn ra gap và hướng nghiên cứu mới. Workflow có thể kiểm soát được, vẫn giữ human boundary ở bước researcher review gap/idea.

**Câu hỏi muốn nhóm challenge:**

- Keyword/concept do AI extract có quá generic không?
- Research gap AI gợi ý có đủ cụ thể hay chỉ là câu chữ đẹp?
- Làm thế nào bắt AI luôn dẫn lại paper gốc để tránh hallucination?
- MVP nên bắt đầu từ PDF full text, abstract, hay notes do researcher đã viết?

## Tự kiểm phần cá nhân

- [x] Có 10 problems, vượt yêu cầu 5+.
- [x] Có nhiều lăng kính: tốn thời gian, lặp lại, AI có thể tốt hơn, pain từ người khác.
- [x] Có top 3 Problem Cards.
- [x] Có workflow trước/sau cho top 3.
- [x] Không chọn Agent mặc định; các card đều giữ human review.
