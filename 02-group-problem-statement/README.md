# Problem Statement & AI Solution Proposal  
## AI Metadata Extraction cho văn bản dự thảo hành chính

**Tên ý tưởng:** AI hỗ trợ trích xuất metadata từ văn bản dự thảo  
**Loại bài toán:** Intelligent Document Processing (IDP) + Workflow Automation  
**Mức chọn:** Workflow có AI hỗ trợ một bước  
**Decision:** Go, sau khi validate nhanh với người dùng thật  

---

## 1. Tóm tắt ý tưởng

Trong các cơ quan, đơn vị hoặc tổ chức có quy trình xử lý văn bản, chuyên viên thường phải upload file dự thảo lên hệ thống và tự nhập các trường thông tin như:

- Trích yếu nội dung văn bản
- Nơi nhận
- Thể loại văn bản

Việc này diễn ra hằng ngày, lặp lại liên tục và dễ gây mất thời gian khi số lượng văn bản lớn. Mỗi văn bản có thể mất khoảng **5–10 phút** để đọc, hiểu, tóm tắt và nhập metadata.

Ý tưởng đề xuất là xây dựng một bước AI trong workflow upload văn bản: khi chuyên viên tải file `.docx` hoặc `.pdf`, AI tự đọc nội dung văn bản và gợi ý sẵn các trường metadata. Chuyên viên chỉ cần rà soát, chỉnh sửa nếu cần, rồi xác nhận lưu.

AI **không tự động lưu, không tự động phê duyệt và không thay người dùng ra quyết định**. AI chỉ đóng vai trò tạo bản nháp thông tin để giảm thao tác nhập liệu thủ công.

---

## 2. Group Convergence — từ nhiều candidate về 1 bài toán

Nhóm không chốt Problem Statement ngay từ đầu. Nhóm đi theo logic của worksheet: trình bày candidate → gom cụm → shortlist → chấm nhanh → chọn một candidate để đào sâu.

### 2.1 Danh sách candidate được đưa ra

| # | Người đưa ra | Candidate problem | Người gặp vấn đề | Điểm nghẽn | Cảm nhận nhanh |
|---:|---|---|---|---|---|
| 1 | Thành viên có background research | Literature Review Wiki by Keyword | AI researcher, PhD student | Tri thức sau khi đọc paper bị rời rạc theo từng paper, khó nhìn gap theo concept | Rõ pain, nhưng scope research tool có thể rộng |
| 2 | Thành viên có background research | So sánh method/dataset/metric giữa các paper | Researcher | Tạo comparison table thủ công, dễ sai khi paper không đồng nhất | Output rõ, nhưng cần corpus paper và kiểm citation kỹ |
| 3 | Thành viên có background research | Weekly research progress update | Researcher, supervisor | Gom notes/logs rải rác thành update hàng tuần | Dễ làm MVP, nhưng ít liên quan bài toán group cuối |
| 4 | Thành viên có kinh nghiệm hành chính/văn bản | AI trích xuất metadata từ văn bản dự thảo hành chính | Chuyên viên văn thư/hành chính | Đọc file và nhập metadata thủ công: trích yếu, nơi nhận, thể loại | Actor, workflow, metric và boundary rõ |
| 5 | Thành viên khác | Tự động kiểm tra form/hồ sơ trước khi nộp | Người nộp hồ sơ, chuyên viên tiếp nhận | Hồ sơ thiếu trường hoặc nhập sai format | Rule có thể đủ cho nhiều case |
| 6 | Thành viên khác | Tóm tắt nội dung văn bản dài cho người duyệt | Lãnh đạo/người duyệt | Mất thời gian đọc toàn văn trước khi quyết định | Cần cẩn trọng vì có rủi ro bỏ sót ý quan trọng |

### 2.2 Gom trùng / cluster

| Cluster | Candidates included | Pattern chung | Ghi chú |
|---|---|---|---|
| Research knowledge workflow | Literature Review Wiki, comparison table, weekly research update | Gom nhiều nguồn tri thức rời rạc thành output có cấu trúc | Hay, nhưng cần domain research và data/citation kiểm kỹ |
| Văn bản hành chính / document workflow | Metadata extraction, tóm tắt văn bản dài | Đọc tài liệu, trích xuất/tóm tắt, đưa vào workflow có người kiểm tra | Gần với bài toán group cuối, workflow rõ |
| Form/rule checking | Kiểm tra form/hồ sơ trước khi nộp | Rule/template có thể bắt lỗi format hoặc trường thiếu | Có thể không cần AI nếu lỗi chủ yếu là cấu trúc |

### 2.3 Shortlist

| Candidate | Vì sao vào shortlist | Rủi ro / điều chưa rõ |
|---|---|---|
| AI trích xuất metadata từ văn bản dự thảo hành chính | Actor rõ, input/output rõ, workflow trước/sau vẽ được, metric thời gian có thể đo, human boundary rõ | Baseline 5-10 phút/văn bản cần validate thật; rủi ro bảo mật với văn bản mật |
| Literature Review Wiki by Keyword | Pain cá nhân mạnh, có workflow và metric thời gian rõ, AI phù hợp vì cần tổ chức tri thức/ngôn ngữ | Scope dễ rộng, khó kiểm chất lượng gap, cần citation chặt để tránh hallucination |
| Kiểm tra form/hồ sơ trước khi nộp | Dễ làm MVP, rule baseline rõ | Có thể Rule đã đủ, AI chưa chắc cần thiết |

### 2.4 Score để đồng thuận

| Candidate | Actor rõ | Workflow rõ | Pain có evidence | Impact đo được | Làm trong lab | So sánh R/W/A được | Nhóm hiểu domain | Tổng |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AI trích xuất metadata từ văn bản dự thảo hành chính | 5 | 5 | 3 | 4 | 5 | 5 | 4 | 31 |
| Literature Review Wiki by Keyword | 5 | 4 | 4 | 4 | 3 | 4 | 4 | 28 |
| Kiểm tra form/hồ sơ trước khi nộp | 4 | 5 | 3 | 4 | 5 | 3 | 4 | 28 |

**Candidate nhóm chọn:** AI trích xuất metadata từ văn bản dự thảo hành chính.

**Vì sao chọn:**  
Candidate này có actor cụ thể, workflow đủ ngắn để phân tích trong lab, input/output rõ, có metric thời gian và acceptance rate, đồng thời có boundary tốt: AI chỉ điền nháp, chuyên viên xác nhận.

**Vì sao không chọn các candidate còn lại:**

- Literature Review Wiki by Keyword: pain rõ và đáng làm, nhưng scope dễ mở rộng thành hệ thống research assistant lớn; chất lượng research gap khó validate trong thời gian lab.
- Kiểm tra form/hồ sơ trước khi nộp: có thể nhiều lỗi xử lý bằng rule/checklist, chưa đủ mạnh để chứng minh cần AI.

**Nếu có disagreement, nhóm xử lý thế nào:**  
Nhóm không vote ngay mà dùng tiêu chí actor rõ, workflow rõ, impact đo được, làm được trong lab, và so sánh No AI / Rule / Workflow / Agent được. Candidate document metadata thắng vì cân bằng tốt nhất giữa độ rõ và độ phù hợp với AI.

---

## 3. Problem Statement v0

| Field | Nội dung |
|---|---|
| **Actor** | Chuyên viên văn thư/hành chính phải upload và xử lý văn bản dự thảo. |
| **Workflow** | Nhận file → đọc văn bản → nhập các trường metadata → kiểm tra → lưu/luân chuyển. |
| **Bottleneck** | Mất thời gian đọc và nhập lại các thông tin như trích yếu, nơi nhận, thể loại văn bản. |
| **Impact** | Mỗi văn bản mất khoảng 5-10 phút; dễ sai hoặc thiếu metadata khi số lượng văn bản nhiều. |
| **Success Metric** | Giảm thời gian nhập metadata xuống dưới 2 phút/văn bản. |
| **Boundary** | AI chỉ gợi ý thông tin, chưa tự lưu hoặc phê duyệt. |

**Điểm còn mơ hồ ở v0:**  
Actor chưa phân biệt rõ nhóm có volume cao; success metric mới có thời gian, chưa có quality metric; boundary chưa nêu rõ loại văn bản không xử lý; AI intervention point chưa cụ thể.

---

## 4. Problem Statement v1

| Field | Nội dung |
|---|---|
| **Actor** | Chuyên viên văn thư, chuyên viên hành chính hoặc người phụ trách upload và xử lý văn bản dự thảo trong cơ quan/đơn vị/tổ chức. |
| **Workflow hiện tại** | Nhận file dự thảo → đọc nội dung văn bản → tự nhập metadata như trích yếu, nơi nhận, thể loại văn bản → kiểm tra → lưu và luân chuyển. |
| **Bottleneck** | Chuyên viên phải tự đọc, hiểu, tóm tắt và nhập lại metadata từ nội dung văn bản. Đây là bước lặp lại hằng ngày, mất thời gian cố định cho từng văn bản và dễ sai sót khi số lượng hồ sơ lớn. |
| **Impact** | Mỗi văn bản mất khoảng 5–10 phút để xử lý metadata. Sai hoặc thiếu metadata có thể khiến hồ sơ phải chỉnh sửa lại, làm chậm tiến độ luân chuyển và phê duyệt. |
| **Success Metric** | Giảm thời gian hoàn thành form metadata từ 5–10 phút xuống dưới 2 phút/văn bản. Đạt trên 85% trường thông tin AI gợi ý được chuyên viên chấp nhận hoặc chỉ cần sửa nhẹ. |
| **Boundary** | AI chỉ tạo bản nháp metadata. Chuyên viên phải kiểm tra và xác nhận trước khi lưu. MVP không áp dụng cho văn bản mật/tối mật hoặc tài liệu có yêu cầu bảo mật đặc biệt. |
| **AI Intervention Point** | AI đọc nội dung file `.docx`/`.pdf` và trích xuất metadata có cấu trúc dạng JSON. |
| **Mức chọn** | Workflow, không phải Agent. |
| **Rủi ro chính** | Automation bias: người dùng quá tin AI và xác nhận mà không kiểm tra kỹ. |
| **Người thật kiểm tra** | Chuyên viên văn thư/hành chính là người rà soát và xác nhận cuối cùng. |

---

## 5. Current Workflow

### 5.1 Sơ đồ workflow hiện tại

```text
[Nhận file dự thảo .docx/.pdf]
        ↓
[Chuyên viên đọc toàn bộ nội dung văn bản]
        ↓
[Tự tóm tắt và nhập Trích yếu]
        ↓
[Rà soát và nhập Nơi nhận]
        ↓
[Chọn Thể loại văn bản]
        ↓
[Kiểm tra lại form]
        ↓
[Bấm Lưu và Luân chuyển]
```

### 5.2 Bảng workflow hiện tại

| Bước | Actor | Input | Output | Thời gian / Tần suất | Handoff | Ghi chú |
|---|---|---|---|---|---|---|
| 1 | Chuyên viên | File dự thảo `.docx` hoặc `.pdf` | Hiểu nội dung chính của văn bản | 3–5 phút/văn bản | Chuyển sang bước nhập metadata | Phải đọc thủ công, dễ mất thời gian nếu văn bản dài. |
| 2 | Chuyên viên | Nội dung văn bản | Trích yếu nội dung | 1–2 phút/văn bản | Nhập vào form | Dễ viết quá dài, quá chung hoặc thiếu ý chính. |
| 3 | Chuyên viên | Phần “Nơi nhận” trong văn bản | Danh sách nơi nhận | 1–2 phút/văn bản | Nhập/chọn vào hệ thống | Dễ sót đơn vị nếu danh sách dài. |
| 4 | Chuyên viên | Nội dung và định dạng văn bản | Thể loại văn bản | 30 giây – 1 phút/văn bản | Chọn dropdown hoặc nhập tay | Có thể nhầm giữa tờ trình, công văn, quyết định, thông báo, báo cáo... |
| 5 | Chuyên viên | Form metadata đã nhập | Bản ghi sẵn sàng lưu | 30 giây – 1 phút/văn bản | Lưu và luân chuyển | Nếu phát hiện sai phải quay lại sửa. |

### 5.3 Bottleneck chính

Bottleneck chính nằm ở bước **đọc hiểu và chuyển nội dung văn bản thành metadata có cấu trúc**. Đây là công việc nhận thức thủ công: đọc, hiểu, tóm tắt, xác định nơi nhận, phân loại thể loại văn bản. Các bước này lặp lại nhiều lần trong ngày và khó tăng tốc nếu chỉ dùng checklist hoặc template.

---

## 6. Future Workflow

### 6.1 Sơ đồ workflow sau tối ưu

```text
[Chuyên viên upload file .docx/.pdf]
        ↓
[AI đọc nội dung và trích xuất metadata]
        ↓
[Form tự động điền bản nháp]
        ↓
[Chuyên viên rà soát từng trường]
        ↓
[Chỉnh sửa nếu cần]
        ↓
[Bấm Xác nhận và Luân chuyển]
```

### 6.2 Vai trò của từng phần

| Thành phần | Vai trò |
|---|---|
| **Rule** | Kiểm tra định dạng cơ bản, loại file, độ dài file, trường bắt buộc, cảnh báo file không hỗ trợ. |
| **AI** | Đọc nội dung văn bản và trích xuất metadata: thể loại văn bản, trích yếu, nơi nhận. |
| **Workflow** | Điều phối các bước: upload file → gọi AI → nhận JSON → fill form → chờ người dùng xác nhận. |
| **Human** | Kiểm tra kết quả, sửa nếu cần, xác nhận lưu và chịu trách nhiệm cuối cùng. |

### 6.3 Output AI kỳ vọng

```json
{
  "the_loai_van_ban": "Tờ trình",
  "trich_yeu": "Về việc đề xuất phê duyệt kế hoạch mua sắm thiết bị công nghệ thông tin năm 2026",
  "noi_nhan": [
    "Sở Tài chính",
    "Sở Thông tin và Truyền thông",
    "Văn phòng UBND",
    "Lưu: VT"
  ],
  "confidence": {
    "the_loai_van_ban": 0.92,
    "trich_yeu": 0.86,
    "noi_nhan": 0.81
  }
}
```

### 6.4 Fallback nếu AI sai

Nếu AI trích xuất sai hoặc thiếu thông tin:

1. Form hiển thị kết quả AI dưới dạng **bản nháp/gợi ý**.
2. Chuyên viên có thể sửa tay từng trường.
3. Nếu AI không tự tin, hệ thống highlight trường đó để người dùng kiểm tra kỹ hơn.
4. Nút “Xác nhận” chỉ bật khi chuyên viên đã rà soát các trường bắt buộc.
5. Không có dữ liệu nào được lưu chính thức nếu chưa có xác nhận của chuyên viên.

---

## 7. Before / After Impact

| Metric | Trước | Sau kỳ vọng | Ghi chú |
|---|---:|---:|---|
| Số bước chính | 6 bước | 4 bước | Giảm các bước đọc và nhập liệu lặp lại. |
| Tổng thời gian xử lý metadata | 5–10 phút/văn bản | Dưới 2 phút/văn bản | Mục tiêu MVP nên đo bằng timer thật. |
| Số bước thủ công | 4–5 bước | 1–2 bước | Chuyên viên chuyển từ nhập liệu sang kiểm duyệt. |
| Bottleneck chính | Đọc hiểu và nhập metadata thủ công | Rà soát kết quả AI | Bottleneck được chuyển sang bước kiểm tra nhanh. |
| Tỷ lệ chấp nhận gợi ý | Chưa có | >85% trường được chấp nhận hoặc sửa nhẹ | Dùng để đánh giá AI có đủ hữu ích không. |
| Risk mới | Nhập sai do mệt, sót thông tin | Automation bias | Cần UI bắt người dùng rà soát trước khi xác nhận. |

---

## 8. Phase 4 — Quick Validation

### 8.1 Phương án validation chọn

**Chọn Option A — Quick interviews**

Phỏng vấn nhanh 2–3 người có kinh nghiệm xử lý văn bản hành chính, văn thư, hoặc từng dùng hệ thống quản lý văn bản. Mục tiêu là kiểm chứng pain thật, baseline thời gian thật và mức độ sẵn sàng dùng AI gợi ý.

### 8.2 Câu hỏi phỏng vấn

1. Lần gần nhất bạn phải upload hoặc xử lý một file dự thảo lên hệ thống là khi nào?
2. Bạn thường phải nhập những trường thông tin nào từ file đó?
3. Bước nào mất thời gian hoặc khó chịu nhất?
4. Trung bình một văn bản bạn mất bao lâu để đọc và nhập metadata?
5. Bạn thường gặp lỗi gì: sai trích yếu, thiếu nơi nhận, nhầm thể loại hay lỗi khác?
6. Hiện tại bạn workaround thế nào để làm nhanh hơn?
7. Nếu hệ thống tự điền nháp các trường này, bạn có sẵn sàng dùng không?
8. Bạn muốn AI tự động làm phần nào, và phần nào vẫn phải để người kiểm tra?
9. Loại văn bản nào không được phép đưa vào hệ thống AI?
10. Với kết quả AI, bạn chấp nhận mức độ sai/sửa như thế nào?

### 8.3 Bảng kết quả validation dự kiến

| Nguồn | Số người / số mẫu | Tín hiệu xác nhận | Tín hiệu phản bác | Nhóm sửa problem thế nào |
|---|---:|---|---|---|
| Interview | 2–3 chuyên viên văn thư/hành chính | Nhiều người xác nhận mất thời gian khi nhập trích yếu, nơi nhận, thể loại văn bản; thường phải đọc toàn bộ file để nhập đúng. | Một số văn bản có tính mật hoặc không được phép xử lý bằng cloud/API bên ngoài. | Giới hạn MVP cho văn bản thường, không mật; AI chỉ điền nháp; ưu tiên chạy local/private cloud nếu cần. |
| Survey/poll | 5–10 người từng xử lý văn bản | Có tần suất xử lý lặp lại hằng ngày/tuần; mức độ đáng giải quyết >= 4/5. | Nếu đa số chỉ xử lý vài văn bản/tháng thì pain chưa đủ mạnh. | Tập trung vào nhóm có volume cao: văn thư, hành chính, đơn vị có nhiều công văn/tờ trình. |
| Log/review | 10–20 văn bản mẫu không mật | Có đủ thông tin để trích xuất 3 trường chính. | File scan kém chất lượng, thiếu phần nơi nhận hoặc định dạng quá lệch. | MVP ưu tiên `.docx` và PDF text trước; PDF scan/OCR để phase sau. |

---

## 9. Phase 4.2 — Research giải pháp đã có

### 9.1 Existing solutions / tools / patterns

| Nguồn / tool / case | Link | Họ giải quyết phần nào? | Điểm mạnh | Khoảng trống / rủi ro | Bài học cho nhóm |
|---|---|---|---|---|---|
| VNPT iOffice | https://vpdt.vnptioffice.vn/qlvbdh/main | Hệ thống quản lý văn bản và điều hành. | Đã quen thuộc với bối cảnh quản lý văn bản, luân chuyển và điều hành trong tổ chức. | Chưa đủ căn cứ để khẳng định hệ thống đã/ chưa có tính năng AI tự trích xuất metadata từ file dự thảo. | Không nên làm lại cả hệ thống VBDH; nên định vị là AI-plugin hoặc bước hỗ trợ khi upload văn bản. |
| Rossum Intelligent Document Processing | https://rossum.ai/intelligent-document-processing/ | Tự động trích xuất dữ liệu từ tài liệu và hỗ trợ workflow xử lý tài liệu. | Mạnh về IDP, giảm nhập liệu thủ công, xử lý layout thay đổi. | Chủ yếu phục vụ tài liệu giao dịch/doanh nghiệp; chưa tối ưu riêng cho văn bản hành chính Việt Nam. | Có thể học pattern: AI extract → human validation → sync xuống hệ thống đích. |
| Nghị định 30/2020/NĐ-CP | https://vanban.chinhphu.vn/?docid=199378&pageid=27160 | Quy định về công tác văn thư, liên quan đến thể thức và quản lý văn bản hành chính. | Là căn cứ để hiểu cấu trúc, thuật ngữ và chuẩn văn bản hành chính Việt Nam. | MVP không nên claim “tuân thủ tuyệt đối” nếu chưa kiểm thử đầy đủ. | Có thể dùng làm guideline để thiết kế taxonomy loại văn bản và prompt/schema trích xuất. |

### 9.2 Nhận xét research

Các hệ thống quản lý văn bản hiện có thường tập trung vào luân chuyển, điều hành, lưu trữ và xử lý quy trình. Khoảng trống nhóm muốn kiểm chứng là bước **tự động đọc file dự thảo và gợi ý metadata ngay khi upload**.

Các nền tảng IDP quốc tế cho thấy pattern này khả thi: AI trích xuất dữ liệu từ tài liệu, sau đó con người xác thực trước khi đồng bộ vào hệ thống. Tuy nhiên, để áp dụng cho bối cảnh văn bản hành chính Việt Nam, hệ thống cần hiểu ngôn ngữ hành chính, bố cục văn bản và các trường metadata đặc thù.

---

## 10. Phase 6 — No AI / Rule / Workflow / Agent Decision

### 10.1 Ma trận độ phù hợp AI

| Câu hỏi | Trả lời | Kết luận |
|---|---|---|
| Output có thể khác nhau mỗi lần mà vẫn chấp nhận được không? | Có. Trích yếu có thể viết khác nhau một chút nhưng vẫn đúng nghĩa. | Độ mơ hồ cao. |
| Cần phối hợp 3+ nguồn dữ liệu không? | Không. MVP chỉ cần file văn bản đầu vào. | Độ phức tạp thấp. |
| AI có cần tự quyết định bước tiếp theo không? | Không. Quy trình cố định. | Không cần Agent. |
| Nếu AI sai, có người kiểm tra không? | Có. Chuyên viên kiểm tra trước khi lưu. | Có human boundary rõ. |

**Kết luận:** Bài toán nằm ở ô **độ mơ hồ cao, độ phức tạp thấp**. Cách phù hợp nhất là **Workflow có AI hỗ trợ một bước**, không cần Agent.

### 10.2 So sánh No AI / Rule / Workflow / Agent

| Mức | Phương án cho bài toán | Khi nào đủ | Rủi ro | Chọn? |
|---|---|---|---|---|
| **No AI / process fix** | Giữ quy trình thủ công nhưng chuẩn hóa form, hướng dẫn nhập trích yếu/nơi nhận/thể loại, checklist trước khi lưu. | Đủ nếu số lượng văn bản thấp hoặc pain chủ yếu do thiếu hướng dẫn. | Không giảm đáng kể bước đọc hiểu và nhập metadata; vẫn tốn 5-10 phút/văn bản. | Không chọn làm hướng chính, nhưng dùng checklist làm fallback. |
| **Rule** | Dùng regex/template để bắt các cụm như “Kính gửi”, “Nơi nhận”, “V/v”. | Khi mọi văn bản có format chuẩn và nội dung cực kỳ nhất quán. | Dễ vỡ nếu format lệch, xuống dòng khác, hoặc trích yếu cần tóm tắt ngữ nghĩa. | Không chọn. |
| **Workflow** | Pipeline cố định: upload file → AI extract JSON → fill form → chuyên viên kiểm tra → lưu. | Khi quy trình rõ, chỉ có một bước cần AI xử lý ngôn ngữ tự nhiên. | AI có thể nhầm trường hoặc tóm tắt chưa chuẩn. Cần người kiểm tra. | Chọn. |
| **Agent** | AI tự đọc, tự mở phần mềm, tự quyết định bước tiếp theo hoặc tự gửi văn bản. | Khi quy trình phức tạp, nhiều nguồn, cần AI tự lập kế hoạch. | Rủi ro cao: sai quy trình, gửi nhầm, vượt quyền người dùng. | Không chọn. |

### 10.3 Vì sao chọn Workflow?

Chọn Workflow vì bài toán có chuỗi bước cố định và có thể kiểm soát rõ:

```text
Upload file → Extract text → AI classify/extract → Fill form → Human review → Confirm
```

AI chỉ cần xử lý phần khó nhất: chuyển nội dung văn bản tự do thành metadata có cấu trúc. Các bước còn lại có thể xử lý bằng rule, form validation và logic hệ thống.

### 10.4 Vì sao không chọn mức đơn giản hơn?

Không chọn No AI/process fix làm hướng chính vì checklist và template chỉ giảm lỗi nhập liệu, chưa giảm được bước đọc hiểu và tóm tắt nội dung văn bản. Không chọn Rule vì rule khó tóm tắt nội dung văn bản và khó xử lý các cách trình bày khác nhau. Rule có thể hỗ trợ kiểm tra định dạng hoặc bắt một số pattern đơn giản, nhưng không đủ để hiểu ngữ nghĩa và tạo trích yếu phù hợp.

### 10.5 Vì sao không chọn Agent?

Không chọn Agent vì AI không cần tự lập kế hoạch, không cần tự quyết định gửi/lưu/phê duyệt văn bản. Cho Agent quyền thao tác sâu trong hệ thống sẽ làm tăng rủi ro bảo mật và rủi ro vận hành không cần thiết.

---

## 11. Final Decision

| Câu hỏi | Yes / Not Yet / No | Ghi chú |
|---|---|---|
| Actor và workflow đã rõ chưa? | Yes | Chuyên viên văn thư/hành chính, workflow upload và nhập metadata. |
| Baseline và success metric đã đo được chưa? | Not Yet | Có baseline giả định 5–10 phút/văn bản, cần validate bằng phỏng vấn/timer thật. |
| Có data/input đủ dùng chưa? | Yes | MVP chỉ cần file văn bản không mật, ưu tiên `.docx` và PDF text. |
| Nếu AI sai, hậu quả có chấp nhận được không? | Yes | Vì AI chỉ điền nháp, chuyên viên kiểm tra trước khi lưu. |
| Có người review/owner vận hành không? | Yes | Chuyên viên là người review và xác nhận cuối cùng. |
| Có cách non-AI đơn giản hơn không? | Not Enough | Template/checklist giúp giảm lỗi nhưng không tự động đọc hiểu và tóm tắt nội dung. Cần test xem rule/template giải được bao nhiêu %. |

## Decision: Go

### Lý do

Bài toán có input/output rõ ràng, workflow rõ ràng, tần suất sử dụng cao và AI can thiệp đúng vào bottleneck: đọc hiểu văn bản tự do và trích xuất metadata có cấu trúc. Rủi ro có thể kiểm soát bằng human-in-the-loop, giới hạn phạm vi MVP và không xử lý văn bản mật.

Tuy nhiên, trước khi pitch như một sản phẩm lớn, nhóm cần validate nhanh 2 điểm:

1. Baseline thời gian 5–10 phút/văn bản có đúng với người dùng thật không?
2. Người dùng có thật sự muốn AI tự điền 3 trường này không, hay pain lớn nhất nằm ở bước khác?

---

## 12. MVP / Pilot nhỏ nhất

### 12.1 Mục tiêu pilot

Kiểm chứng liệu AI có thể giảm thời gian nhập metadata và tạo gợi ý đủ tốt để chuyên viên chấp nhận hay không.

### 12.2 Phạm vi MVP

MVP chỉ xử lý:

- File `.docx`
- PDF có text rõ ràng
- Văn bản không mật
- 3 trường metadata:
  - Thể loại văn bản
  - Trích yếu nội dung văn bản
  - Nơi nhận

Chưa xử lý trong MVP:

- Văn bản mật/tối mật
- PDF scan chất lượng thấp
- Ký số
- Luân chuyển/phê duyệt tự động
- Tích hợp sâu vào hệ thống VBDH thật

### 12.3 Flow MVP

```text
[Upload file]
    ↓
[Extract text]
    ↓
[LLM trích xuất JSON metadata]
    ↓
[Hiển thị form điền sẵn]
    ↓
[Người dùng sửa nếu cần]
    ↓
[Người dùng bấm Confirm]
    ↓
[Ghi lại: thời gian xử lý + trường nào bị sửa]
```

### 12.4 Chỉ số đo pilot

| Metric | Cách đo | Mục tiêu |
|---|---|---|
| Thời gian hoàn thành form | Bấm giờ từ lúc upload đến lúc confirm | < 2 phút/văn bản |
| Acceptance rate | Số trường AI gợi ý được giữ nguyên hoặc sửa nhẹ / tổng số trường | > 85% |
| Edit distance cho trích yếu | So sánh trích yếu AI với bản cuối do người dùng sửa | Càng thấp càng tốt |
| Tỷ lệ sai nghiêm trọng | Số lần AI điền sai làm người dùng phải viết lại toàn bộ | < 10% |
| User rating | Người dùng chấm mức hữu ích 1–5 | >= 4/5 |

### 12.5 Bộ test nhỏ nhất

- 10–20 văn bản không mật
- Ít nhất 3 loại văn bản khác nhau: công văn, tờ trình, quyết định/thông báo
- 2–3 người dùng thật hoặc người có kinh nghiệm xử lý văn bản
- So sánh thời gian:
  - Làm thủ công
  - Làm với AI gợi ý

---

## 13. Rủi ro và cách giảm thiểu

| Rủi ro | Mô tả | Cách giảm thiểu |
|---|---|---|
| Automation bias | Người dùng quá tin AI và xác nhận sai. | UI bắt rà soát từng trường; highlight trường confidence thấp; không tự động lưu. |
| Sai trích yếu | AI tóm tắt thiếu ý hoặc viết quá chung. | Cho phép sửa tay; giới hạn độ dài; prompt theo mẫu hành chính; lưu feedback để cải thiện. |
| Nhầm nơi nhận | AI lấy nhầm cơ quan ban hành hoặc đơn vị trong nội dung thành nơi nhận. | Dùng schema rõ; highlight nguồn trích trong văn bản; cho người dùng chọn lại. |
| Bảo mật dữ liệu | Văn bản nội bộ không được phép gửi lên cloud ngoài. | MVP chỉ dùng văn bản không mật; nếu triển khai thật cần private cloud/on-premise hoặc mô hình được phê duyệt. |
| Format file khác nhau | `.docx`, PDF text, PDF scan có chất lượng khác nhau. | MVP ưu tiên `.docx` và PDF text; OCR để phase sau. |
| Tích hợp hệ thống | Hệ thống VBDH hiện có có thể khó tích hợp. | MVP làm dạng standalone/prototype; sau đó mới tính API/plugin. |

---

## 14. Scope nên giữ trong bài

### Nên nói

- Đây là workflow automation có AI hỗ trợ một bước.
- AI chỉ trích xuất và gợi ý metadata.
- Human-in-the-loop là bắt buộc.
- MVP chỉ xử lý văn bản không mật.
- Metric cần đo bằng pilot thật.
- Success không phải “AI đúng 100%”, mà là giảm thời gian và giảm số trường phải nhập tay.

### Không nên nói quá

- Không nói “tỷ lệ lỗi về 0%”.
- Không nói “tuân thủ tuyệt đối Nghị định 30” khi chưa kiểm thử.
- Không nói “thay thế chuyên viên văn thư”.
- Không nói “AI tự động phê duyệt/luân chuyển văn bản”.
- Không claim hệ thống hiện có không có AI nếu chưa có bằng chứng.

---

## 15. One-liner pitch

> Chuyên viên văn thư mất 5–10 phút để đọc văn bản dự thảo và nhập metadata như trích yếu, nơi nhận, thể loại. Giải pháp của nhóm là một workflow AI đọc file và điền nháp các trường này trong form, để chuyên viên chỉ cần rà soát và xác nhận, giúp giảm thời gian xử lý xuống dưới 2 phút/văn bản mà vẫn giữ quyền kiểm soát ở con người.

---

## 16. Bản ngắn để trình bày trong lớp

Nhóm chọn bài toán **AI trích xuất metadata từ văn bản dự thảo hành chính**.

Actor là chuyên viên văn thư hoặc chuyên viên hành chính. Hiện tại, mỗi khi upload file dự thảo lên hệ thống, họ phải đọc nội dung và nhập tay các trường như trích yếu, nơi nhận, thể loại văn bản. Mỗi văn bản mất khoảng 5–10 phút, dễ sai sót khi số lượng văn bản lớn.

Bottleneck nằm ở bước đọc hiểu và chuyển nội dung văn bản tự do thành metadata có cấu trúc. Non-AI alternative như template hoặc checklist chỉ giảm lỗi, nhưng vẫn yêu cầu người dùng tự đọc và nhập.

Giải pháp đề xuất là một workflow AI: người dùng upload file `.docx` hoặc `.pdf`, AI đọc nội dung và trả về JSON metadata, hệ thống điền sẵn vào form, chuyên viên kiểm tra và xác nhận. AI chỉ tạo bản nháp, không tự lưu, không tự phê duyệt và không xử lý văn bản mật trong MVP.

Nhóm chọn mức **Workflow**, không chọn Agent, vì quy trình cố định và AI không cần tự quyết định bước tiếp theo. Pilot nhỏ nhất là test với 10–20 văn bản không mật, đo thời gian xử lý và tỷ lệ trường AI gợi ý được chấp nhận. Decision hiện tại là **Go**, nhưng cần validate nhanh với 2–3 người dùng thật để xác nhận baseline và pain.

---

## 17. Tài liệu tham khảo

1. Chính phủ Việt Nam — Nghị định số 30/2020/NĐ-CP về công tác văn thư:  
   https://vanban.chinhphu.vn/?docid=199378&pageid=27160

2. VNPT iOffice — Hệ thống quản lý văn bản và điều hành:  
   https://vpdt.vnptioffice.vn/qlvbdh/main

3. Rossum — Intelligent Document Processing:  
   https://rossum.ai/intelligent-document-processing/

4. Rossum — AI Document Processing for Transactional Workflows:  
   https://rossum.ai/

---

## 18. Tự kiểm bài group

- [x] Có nhật ký hội tụ từ nhiều candidates về một candidate problem.
- [x] Có quick validation plan và ghi rõ phần nào chưa validate thật.
- [x] Có research giải pháp đã có, kèm link nguồn.
- [x] Có workflow hiện tại và workflow tương lai.
- [x] Có Problem Statement v0 và v1.
- [x] Có metric baseline, target và cách đo.
- [x] Có boundary: AI không tự lưu, không tự phê duyệt, không xử lý văn bản mật trong MVP.
- [x] Có so sánh No AI / Rule / Workflow / Agent.
- [x] Có final decision Go với điều kiện validate tiếp.
- [x] Có MVP/pilot nhỏ nhất, risk và cách giảm thiểu.
