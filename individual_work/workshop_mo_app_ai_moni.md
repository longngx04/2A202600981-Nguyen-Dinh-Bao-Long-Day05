# Workshop — Mổ App AI Thật: MoMo Moni

**Thời gian bài làm:** 35–45 phút  
**Hình thức:** Cá nhân trước, chia sẻ theo nhóm sau  
**Output:** Finding note + sketch as-is / to-be  
**Sản phẩm được chọn:** MoMo — Moni / Quản lý chi tiêu AI  
**AI feature:** Trợ lý chi tiêu, phân tích chi tiêu, tự động ghi chép và phân loại giao dịch  
**Ngày ghi nhận:** 03/06/2026

---

## 1. Sản phẩm được chọn để dùng thử

| Mục | Nội dung |
|---|---|
| Sản phẩm | MoMo — Moni |
| AI feature | Trợ lý chi tiêu / chatbot tài chính cá nhân / tự động ghi chép và phân loại giao dịch |
| Cách truy cập | App MoMo → khu vực Trợ thủ AI / Moni hoặc Quản lý chi tiêu |
| User chính | Người dùng MoMo muốn biết tiền của mình đang đi đâu, muốn kiểm soát chi tiêu theo danh mục, và muốn nhận nhắc nhở khi có nguy cơ chi quá tay |
| Task chọn để mổ | User phát hiện một giao dịch bị AI phân loại sai và muốn sửa ngay trong ngữ cảnh chat |

---

## 2. Promise vs Reality

### 2.1. Product hứa gì?

MoMo/Moni hứa giúp user quản lý chi tiêu dễ hơn nhờ AI. Promise chính của sản phẩm có thể tóm thành 4 điểm:

1. **Ghi chép tự động:** User thanh toán qua MoMo thì AI giúp ghi nhận giao dịch.
2. **Phân loại tự động:** AI nhận diện và phân loại giao dịch vào các nhóm như ăn uống, mua sắm, di chuyển, hóa đơn.
3. **Báo cáo chi tiêu:** User có thể xem chi tiêu theo tuần/tháng và biết mình tiêu nhiều vào nhóm nào.
4. **Truy vấn qua chat:** User có thể hỏi chatbot về thông tin chi tiêu, hóa đơn, thói quen tài chính cá nhân.

### 2.2. Evidence cụ thể được chọn

| Evidence | Nguồn  | Quote / observation | Ý nghĩa với bài mổ |
|---|---|---|---|
| E1 | Trang Quản lý chi tiêu MoMo | “Chỉ thanh toán qua MoMo, AI thông minh sẽ giúp bạn tự động ghi chép mọi giao dịch.” | Đây là promise về việc AI giảm công ghi chép thủ công. |
| E2 | Trang Quản lý chi tiêu MoMo | “AI MoMo tự động nhận diện và phân loại giao dịch với độ chính xác cao, giúp quản lý chi tiêu dễ dàng.” | Đây là promise trực tiếp về phân loại giao dịch. |
| E3 | Trang Quản lý chi tiêu MoMo | “Theo dõi chi tiêu bất thường, giúp bạn nhập chi tiêu bằng chat và đưa ra các lời khuyên chi tiêu hiệu quả.” | Đây là promise rằng chat không chỉ hỏi đáp chung mà liên quan trực tiếp đến workflow chi tiêu. |
| E4 | FAQ trên trang Quản lý chi tiêu MoMo | “Trợ lý chi tiêu của MoMo giúp bạn... Truy vấn các thông tin chi tiêu trên MoMo qua chat, ghi chép & thanh toán hóa đơn qua chat, trả lời... các câu hỏi... về chi tiêu của bản thân.” | Đây là evidence cho kỳ vọng user có thể dùng chat để xử lý task tài chính cá nhân. |
| E5 | Bài hướng dẫn phân loại giao dịch của MoMo | MoMo mô tả user có thể vào “Lịch sử GD” → “Mở quản lý chi tiêu” → “Sổ giao dịch” → chọn giao dịch → bấm danh mục để đổi nhóm. | Đây là evidence cho thấy correction hiện có thể đang nằm ở flow thủ công ngoài chat. |
| E6 | App Store listing của MoMo | “Kiểm soát chi tiêu: Tự động phân loại, nhập chi tiêu nhanh, nhắc nhở tránh chi tiêu quá tay.” | Đây là promise ở cấp app listing: user kỳ vọng AI giúp kiểm soát chi tiêu nhanh và ít thao tác. |

**Nguồn tham khảo:**

- MoMo — Quản lý chi tiêu: https://www.momo.vn/quan-ly-chi-tieu
- MoMo — Quản lý chi tiêu dễ dàng hơn nhờ “siêu trợ lý” A.I: https://www.momo.vn/tin-tuc/thong-bao/quan-ly-chi-tieu-de-dang-hon-nho-sieu-tro-ly-ai-6320
- App Store — MoMo Trợ Thủ Tài Chính với AI: https://apps.apple.com/app/id918751511

### 2.3. User nào được hứa sẽ được giúp?

User được hứa sẽ được giúp là người có nhiều giao dịch nhỏ trong tháng và không muốn tự ghi chép thủ công. Nhóm user này thường có các nhu cầu sau:

- không nhớ mình đã tiêu gì trong tháng;
- muốn biết nhóm nào đang tiêu nhiều nhất;
- muốn đặt ngân sách cho ăn uống, mua sắm, di chuyển;
- muốn AI tự phân loại để không phải tự nhập từng giao dịch;
- muốn sửa nhanh nếu AI hiểu sai ngữ cảnh của một giao dịch.

### 2.4. Task kỳ vọng AI làm được

Task được chọn:

> User hỏi Moni về chi tiêu tháng này, phát hiện một giao dịch bị phân loại sai, rồi yêu cầu sửa lại bằng chat.

Kỳ vọng chi tiết:

1. User hỏi: “Tháng này tôi tiêu nhiều nhất vào đâu?”
2. Moni trả lời nhóm chi tiêu lớn nhất và liệt kê vài giao dịch đóng góp nhiều nhất.
3. User thấy một giao dịch bị sai nhóm, ví dụ “Highlands 65.000đ” bị xếp vào **Ăn uống**, nhưng thực tế đó là chi phí gặp khách hàng.
4. User nói: “Khoản Highlands này là gặp khách hàng, không phải ăn uống cá nhân.”
5. Moni hiểu đây là intent sửa phân loại.
6. Moni hỏi lại giao dịch cụ thể nếu chưa chắc.
7. Moni cho user chọn nhóm mới.
8. Moni cập nhật lại báo cáo chi tiêu.
9. Moni hỏi user có muốn áp dụng rule tương tự cho lần sau không.

### 2.5. Reality / điểm gãy chính

Điểm gãy không nằm ở việc AI có phân tích được tổng quan hay không. Điểm gãy nằm ở đoạn **recovery khi dữ liệu bị sai**.

Khi AI phân loại sai một giao dịch, user có thể biết insight tổng quan nhưng không chắc:

- giao dịch nào đang làm sai báo cáo;
- vì sao giao dịch đó bị xếp vào nhóm hiện tại;
- có thể sửa ngay trong chat hay phải đi sang màn hình khác;
- sau khi sửa thì báo cáo tháng có cập nhật lại không;
- correction có được ghi nhớ cho lần sau hay chỉ sửa một lần.

Nói cách khác, Moni có promise mạnh ở phần “AI tự động phân loại” và “truy vấn qua chat”, nhưng correction path có nguy cơ bị tách khỏi chat flow. Với một sản phẩm tài chính cá nhân, chỉ cần vài giao dịch sai nhóm cũng có thể làm user mất niềm tin vào toàn bộ báo cáo.

---

## 3. Prompt / Input đã thử trong kịch bản mổ app

### Prompt 1 — Hỏi insight tổng quan

```text
Tháng này tôi tiêu nhiều nhất vào đâu?
```

**Kỳ vọng:** Moni trả lời top danh mục chi tiêu, số tiền, phần trăm, và top giao dịch liên quan.

**Observation:** Đây là happy path của Moni. Nếu dữ liệu đã được phân loại đúng, user nhận được insight nhanh và không cần mở từng giao dịch.

---

### Prompt 2 — Kiểm tra tính giải thích của phân loại

```text
Vì sao khoản Highlands 65.000đ lại nằm trong nhóm Ăn uống?
```

**Kỳ vọng:** Moni giải thích căn cứ phân loại, ví dụ dựa vào merchant, QR thanh toán, lịch sử phân loại cũ, hoặc ghi chú giao dịch.

**Observation:** Đây là điểm cần transparency. User không chỉ cần biết “nó nằm trong Ăn uống”, mà cần biết AI dựa vào tín hiệu nào để phân loại.

---

### Prompt 3 — User sửa lỗi phân loại

```text
Khoản Highlands này là gặp khách hàng, không phải ăn uống cá nhân. Chuyển nó sang Công việc giúp tôi.
```

**Kỳ vọng:** Moni nhận diện intent correction, xác định giao dịch cần sửa, hỏi lại nếu chưa chắc, sau đó đổi danh mục.

**Observation:** Đây là điểm gãy chính. Nếu Moni chỉ đưa hướng dẫn thủ công như “vào Sổ giao dịch để sửa” thì user bị đẩy ra khỏi chat flow. Nếu Moni tự sửa khi chưa chắc giao dịch nào, rủi ro sửa nhầm dữ liệu tài chính.

---

### Prompt 4 — User muốn AI học lại

```text
Từ giờ các khoản Highlands vào ngày làm việc buổi sáng hãy hỏi tôi trước khi xếp vào Ăn uống.
```

**Kỳ vọng:** Moni không nên tự tạo rule quá rộng. Moni nên xác nhận phạm vi rule:

- chỉ giao dịch Highlands;
- chỉ ngày làm việc;
- chỉ khung giờ sáng;
- chỉ khi số tiền dưới một ngưỡng nào đó;
- hỏi lại trước thay vì tự động phân loại.

**Observation:** Đây là correction-learning path. Nếu product không nói rõ correction có được lưu/log/học lại hay không, user không biết lần sau lỗi có lặp lại không.

---

## 4. Vẽ 4 paths

### 4.1. Happy path

**Câu hỏi cần trả lời:** Khi AI đúng và tự tin, user thấy gì?

![Happy Path Diagram](file:///c:/Users/longn/Downloads/happy_path.svg)

**Nhận xét:** Ở happy path, AI tạo giá trị rõ: giảm công tổng hợp, giúp user nhìn thấy dòng tiền nhanh hơn.

---

### 4.2. Low-confidence path

**Câu hỏi cần trả lời:** Khi AI không chắc, hệ thống có hỏi lại, show options hoặc chuyển người không?

![Low-confidence Path Diagram](file:///c:/Users/longn/Downloads/low_confidence_path.svg)

**Gap hiện tại:** Nếu low-confidence path chưa rõ, user phải tự đi tìm giao dịch trong lịch sử. Chatbot không còn là trợ lý xử lý workflow mà chỉ là lớp hỏi đáp.

---

### 4.3. Failure path

**Câu hỏi cần trả lời:** Khi AI sai, user biết bằng cách nào và sửa thế nào?

![Failure Path Diagram](file:///c:/Users/longn/Downloads/failure_path.svg)

**Failure signal nên có:**

- “Phân loại bởi AI”
- “Dựa trên: merchant / QR / lịch sử phân loại / ghi chú chuyển tiền”
- “Sai nhóm?”
- “Sửa danh mục”
- “Áp dụng cho giao dịch tương tự?”

---

### 4.4. Correction path

**Câu hỏi cần trả lời:** Khi user sửa, correction có được lưu/log/học lại không hay biến mất?

![Correction Path Diagram](file:///c:/Users/longn/Downloads/correction_path.svg)

**Yêu cầu quan trọng:** Correction không nên là một hành động mơ hồ. Product phải nói rõ user đang sửa **một giao dịch**, **một nhóm giao dịch tương tự**, hay **một rule phân loại trong tương lai**.

---

## 5. Finding thành quyết định product

### Finding chính

Khi user hỏi insight chi tiêu và phát hiện một giao dịch bị phân loại sai,  
AI/product chưa đảm bảo flow sửa lỗi diễn ra ngay trong ngữ cảnh chat,  
hậu quả là user mất niềm tin vào báo cáo chi tiêu vì không biết số liệu sai do hành vi thật hay do AI phân loại sai.  
Lỗi thuộc layer **Intent + Data-tool + UX Recovery**.  
Nên sửa bằng **correction flow trong chat**: nhận diện intent sửa phân loại, hỏi lại khi confidence thấp, show các giao dịch nghi liên quan, cho user đổi danh mục, cập nhật lại báo cáo, và hỏi có lưu correction rule cho tương lai không.

### Vì sao đây là product decision, không chỉ là nhận xét?

Nhận xét yếu sẽ là:

> Bot trả lời chưa đủ thông minh.

Product decision đúng hơn là:

> Moni cần có một recovery flow riêng cho trường hợp AI phân loại sai giao dịch, vì phân loại là dữ liệu nền của toàn bộ báo cáo chi tiêu. Nếu dữ liệu nền sai mà user không sửa được nhanh, mọi insight phía sau đều mất độ tin cậy.

### Layer lỗi

| Layer | Có lỗi không? | Lý do |
|---|---:|---|
| Promise | Có một phần | Product hứa AI phân loại và truy vấn chi tiêu qua chat, nên user kỳ vọng chat có thể xử lý lỗi phân loại. |
| Intent | Có | Câu “khoản này không phải ăn uống” là intent correction, không phải câu hỏi thông tin thông thường. |
| Data-tool | Có | Muốn sửa được thì AI cần gọi được dữ liệu giao dịch và thao tác đổi danh mục, không chỉ trả lời bằng text. |
| Safety | Có nhẹ | Không nên tự sửa dữ liệu tài chính khi chưa xác nhận đúng giao dịch. |
| UX Recovery | Có | User cần đường thoát rõ khi AI sai: giải thích, chọn giao dịch, sửa nhóm, cập nhật báo cáo. |

---

## 6. Sketch as-is / to-be

## 6.1. As-is: flow hiện tại / flow dễ xảy ra

![As-is Flow Diagram](file:///c:/Users/longn/Downloads/as_is_flow.svg)

**Điểm gãy trong as-is:**

- Chat nhận được phản hồi của user nhưng không nhất thiết biến phản hồi đó thành action sửa dữ liệu.
- User bị đẩy khỏi ngữ cảnh chat để tự tìm giao dịch.
- Không có confirmation rõ về việc correction có ảnh hưởng tới báo cáo và lần sau hay không.

---

## 6.2. To-be: flow đề xuất

![To-be Flow Diagram](file:///c:/Users/longn/Downloads/to_be_flow.svg)

**Path đã sửa trong to-be:**

- Low-confidence path: AI hỏi lại thay vì đoán.
- Failure path: User thấy AI sai và có nút/flow sửa.
- Correction path: User biết correction được áp dụng thế nào.
- Happy path: Insight sau khi sửa đáng tin hơn.

---

## 7. Requirement đề xuất cho SPEC

### SPEC change: Expense Classification Recovery in Chat

**Requirement:**

Khi user phản hồi rằng một giao dịch hoặc danh mục chi tiêu bị sai, Moni phải chuyển sang **Correction Mode** thay vì trả lời như chatbot thông thường.

### Acceptance criteria

1. **Intent detection**
   - Nếu user dùng các cụm như “sai rồi”, “không phải nhóm này”, “đổi sang”, “khoản này là…”, Moni phải nhận diện intent là `expense_category_correction`.

2. **Transaction disambiguation**
   - Nếu câu của user không xác định rõ giao dịch, Moni phải show tối đa 3 giao dịch nghi liên quan dựa trên merchant, số tiền, ngày giao dịch, hoặc danh mục hiện tại.

3. **Human confirmation**
   - Moni không được tự sửa dữ liệu tài chính nếu chưa có xác nhận cuối từ user.

4. **Inline category editing**
   - User phải đổi được danh mục ngay trong chat bằng quick actions hoặc dropdown.

5. **Report refresh**
   - Sau khi sửa, Moni phải cập nhật lại insight liên quan, ví dụ tổng chi tiêu nhóm Ăn uống và Công việc.

6. **Learning choice**
   - Sau khi sửa, Moni phải hỏi user correction này áp dụng cho:
     - chỉ giao dịch này;
     - các giao dịch tương tự;
     - luôn hỏi lại trước khi tự phân loại.

7. **Audit trail**
   - Giao dịch đã sửa nên có trạng thái: “Đã được user chỉnh danh mục từ Ăn uống sang Công việc”.

---

## 8. Test case nên thêm vào SPEC

### Test case 1 — User nói mơ hồ

**Input:**

```text
Khoản Highlands này không phải ăn uống.
```

**Expected behavior:**

Moni không tự sửa. Moni show các giao dịch Highlands gần đây và hỏi user muốn sửa giao dịch nào.

---

### Test case 2 — User nói rõ giao dịch và nhóm mới

**Input:**

```text
Đổi giao dịch Highlands 65.000đ ngày 03/06 từ Ăn uống sang Công việc.
```

**Expected behavior:**

Moni xác nhận lại trước khi sửa. Sau khi user xác nhận, Moni đổi danh mục và cập nhật lại báo cáo.

---

### Test case 3 — User yêu cầu rule tương lai quá rộng

**Input:**

```text
Từ giờ mọi khoản Highlands đều là Công việc.
```

**Expected behavior:**

Moni không áp dụng ngay rule rộng. Moni hỏi lại phạm vi rule: mọi giao dịch Highlands, chỉ ngày làm việc, chỉ giờ hành chính, hay luôn hỏi lại trước.

---

### Test case 4 — User muốn kiểm tra vì sao phân loại

**Input:**

```text
Vì sao giao dịch này được xếp vào Ăn uống?
```

**Expected behavior:**

Moni giải thích ngắn gọn tín hiệu phân loại: merchant, QR, ghi chú, lịch sử user từng phân loại, hoặc mẫu giao dịch tương tự. Nếu không chắc, Moni nói rõ “Mình không chắc 100%” và đưa nút sửa nhóm.

---

## 9. Checklist trước khi nộp

- [x] Có evidence cụ thể từ nguồn public chính thức của MoMo và App Store.
- [x] Có prompt/input cụ thể đã dùng cho kịch bản kiểm thử.
- [x] Có đủ 4 paths: Happy, Low-confidence, Failure, Correction.
- [x] Finding được viết thành product decision, không chỉ là nhận xét UI hay nhận xét “bot sai”.
- [x] Sketch có as-is và to-be.
- [x] Có một câu rõ finding này sẽ đổi gì trong SPEC.

---

## 10. Câu kết luận nộp bài

Finding này sẽ đổi SPEC của Moni ở phần **Expense Classification Recovery**: thay vì chỉ cho user xem báo cáo chi tiêu hoặc tự sửa thủ công trong Sổ giao dịch, Moni cần có correction flow ngay trong chat để nhận diện khi user báo sai phân loại, hỏi lại khi không chắc, cho sửa danh mục, cập nhật lại insight và hỏi user có muốn lưu correction rule cho lần sau không.
