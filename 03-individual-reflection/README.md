# 03 — Individual Reflection

## Tôi đã tham gia vào phần nào?

| Hoạt động | Tôi đã làm gì? | Kết quả / ảnh hưởng |
|---|---|---|
| Scan cá nhân | Scan 10 problems từ workflow nghiên cứu AI: đọc paper, so sánh literature, tìm gap, thiết kế experiment, viết update. | Có đủ dữ liệu cá nhân để chọn top 3 và pitch với nhóm. |
| Pitch Problem Card | Chuẩn bị pitch chính cho bài “Literature Review Wiki by Keyword”. | Làm rõ pain không chỉ là đọc paper lâu, mà là tri thức bị tổ chức rời rạc theo paper thay vì theo concept. |
| Challenge bài của bạn khác | Tập trung hỏi về actor, workflow thật, metric và boundary: ai dùng, mất bao lâu, AI được phép làm gì, người thật kiểm tra ở đâu. | Giúp nhóm tránh nhảy thẳng sang Agent hoặc solution quá rộng. |
| Gom trùng / cluster | Nhìn các problem theo nhóm: research/literature, document workflow, reporting/update, automation có human review. | Nhóm có cơ sở so sánh candidate thay vì vote cảm tính. |
| Chọn candidate problem | Đồng thuận chọn bài group “AI trích xuất metadata từ văn bản dự thảo hành chính”. | Bài group có actor, workflow, metric và boundary rõ hơn trong phạm vi lab. |
| Validation / research | Đóng góp hướng cần validate: baseline 5-10 phút/văn bản, mức sẵn sàng dùng AI, giới hạn văn bản mật, giải pháp IDP đã có. | Nhóm giữ decision Go nhưng ghi rõ cần validate người dùng thật. |
| Workflow nhóm | Đóng góp cách tách current/future workflow và human boundary. | Workflow thể hiện rõ AI chỉ điền nháp metadata, không tự lưu/phê duyệt. |
| Problem Statement | Góp ý để statement có đủ actor, workflow, bottleneck, impact, success metric, boundary. | Problem Statement v1 rõ hơn, đo được hơn. |
| Rule / Workflow / Agent | Lập luận chọn Workflow thay vì Agent. | Nhóm tránh overbuild; Rule dùng cho kiểm tra file/form, AI dùng cho bước extract, human review giữ quyền quyết định. |
| Decision | Đồng thuận Go với scope MVP nhỏ. | Decision có điều kiện: cần validate baseline và người dùng thật trước khi pitch lớn. |

## Bảng dùng AI trong quá trình làm bài

| Phase | Tôi dùng AI để làm gì? | AI hữu ích ở đâu? | AI sai/hời hợt ở đâu? | Tôi sửa gì bằng nhận định của mình? |
|---|---|---|---|---|
| Scan | Gợi ý thêm góc nhìn sau khi đã tự scan workflow research. | Giúp mở rộng từ “đọc paper lâu” sang các pain như comparison table, gap finding, weekly update. | Một số gợi ý quá rộng kiểu “AI research assistant toàn năng”. | Chỉ giữ problem có actor, workflow và dấu hiệu thật. |
| Problem Card | Nhờ AI phản biện actor, bottleneck, metric và boundary. | Giúp thấy pain cần viết sâu hơn: tổ chức tri thức theo concept, không chỉ summary từng paper. | AI có xu hướng đề xuất agent/full assistant quá sớm. | Hạ scope về workflow/knowledge organization, giữ researcher review. |
| Workflow | Dùng AI để chuyển mô tả thành current/future workflow dễ đọc. | Nhanh hơn khi tách bước, xác định bottleneck và fallback. | Có lúc AI gom quá nhiều bước vào “AI xử lý hết”. | Tách rõ AI intervention point và human boundary. |
| Research | Dùng AI để gợi ý pattern/solution tương tự cho bài group. | Gợi ý hướng IDP, human validation, structured JSON output. | Có thể đưa claim chưa kiểm được nguồn. | Chỉ giữ nguồn/link nhóm có thể kiểm tra; không dùng số liệu không verify. |
| Problem Statement | Dùng AI như người phản biện field còn mơ hồ. | Nhắc cần metric baseline, target và boundary. | Có thể làm câu chữ đẹp nhưng che mất giả định chưa validate. | Ghi rõ baseline 5-10 phút/văn bản vẫn cần validate thật. |
| Rule / Workflow / Agent | Nhờ AI challenge lựa chọn Workflow vs Agent. | Giúp làm rõ vì sao Agent không cần thiết. | Hay đề xuất thêm tính năng như tự gửi/lưu/phê duyệt. | Giữ phạm vi: AI chỉ điền nháp metadata, chuyên viên xác nhận. |
| Decision | Dùng AI để kiểm tra logic Go / Not Yet / No-Go. | Giúp nhìn ra điều kiện Go: input rõ, workflow rõ, risk kiểm soát được. | Nếu không cẩn thận, AI sẽ làm decision nghe chắc quá. | Chốt “Go, nhưng cần validate nhanh với người dùng thật”. |

## Reflection câu hỏi mở

Tôi học được rằng một problem tốt không phải problem nghe “AI” nhất, mà là problem có actor cụ thể, workflow có thể vẽ được, bottleneck đo được và boundary đủ rõ để biết AI được phép làm gì. Với bài cá nhân, tôi ban đầu dễ bị kéo về hướng làm một assistant nghiên cứu quá rộng. Khi ép mình viết workflow, tôi thấy phần đáng làm nhất không phải “AI đọc mọi paper thay tôi”, mà là tổ chức tri thức literature theo keyword/concept để hỗ trợ researcher tự suy nghĩ tốt hơn.

Khi nghe và làm bài group, tôi thấy bài “AI trích xuất metadata từ văn bản dự thảo hành chính” hợp với lab hơn vì input/output rõ, metric có thể đo, và rủi ro có thể giảm bằng human-in-the-loop. Điểm quan trọng là nhóm không để AI tự lưu, tự phê duyệt hay tự luân chuyển văn bản. AI chỉ tạo bản nháp metadata; chuyên viên vẫn là người kiểm tra và chịu trách nhiệm cuối cùng.

Nhóm có lúc có thể bị solution-first nếu nói quá nhanh về “AI tự động hóa văn bản”. Phần workflow và R/W/A giúp kéo lại: Rule dùng để kiểm tra file, định dạng và trường bắt buộc; AI dùng cho bước đọc hiểu/trích xuất; Workflow điều phối; Human review là boundary. Vì vậy nhóm chọn Workflow, không chọn Agent.

Điều khó nhất khi viết Problem Statement là làm metric đủ cụ thể. Viết “nhanh hơn” hoặc “giảm nhập tay” thì dễ, nhưng bài cần baseline và target: từ 5-10 phút xuống dưới 2 phút/văn bản, acceptance rate trên 85%, tỷ lệ sai nghiêm trọng dưới 10%. Đồng thời phải trung thực rằng baseline này cần validate bằng phỏng vấn/timer thật, chưa nên coi là dữ liệu đã chứng minh.

Nếu làm lại, tôi sẽ challenge nhóm sớm hơn ở phần validation: phỏng vấn 2-3 người thật trước khi chốt decision, hỏi xem pain lớn nhất có đúng là nhập metadata không hay nằm ở luân chuyển/phê duyệt/bảo mật. Tôi cũng sẽ yêu cầu mỗi claim quan trọng trong research phải có nguồn hoặc ghi rõ là giả định.

## Tự kiểm cuối bài

- [x] Cá nhân có 5+ problems và top 3 Problem Cards.
- [x] Tôi đã pitch rõ actor/workflow/bottleneck của bài cá nhân.
- [x] Có ghi vai trò trong nhóm và đóng góp vào artifact cuối.
- [x] Có nói rõ AI hỗ trợ gì, sai/hời hợt ở đâu, và tôi đã sửa bằng nhận định của mình thế nào.
- [x] Tôi giải thích được mạch problem → workflow → metric → boundary → độ phù hợp với AI.
- [x] Tôi hiểu vì sao nhóm chọn Workflow và decision Go có điều kiện validate.
