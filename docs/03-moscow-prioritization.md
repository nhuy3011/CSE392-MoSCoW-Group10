# 03. Phân loại Hạng mục theo Phương pháp MoSCoW

Tài liệu này thực hiện phân loại toàn bộ **27 hạng mục** (`REQ-01` đến `REQ-27`) đã liệt kê ở [02-work-items-requirements.md](./02-work-items-requirements.md) vào 4 nhóm theo phương pháp **MoSCoW**: **Must have**, **Should have**, **Could have**, và **Won't have (this time)**.

---

## 1. Nguyên tắc phân loại và Phân bổ nguồn lực

Để phù hợp với khung thời gian **12 tuần** và tài nguyên GPU giới hạn của đề tài việc phân loại tuân theo các tiêu chí sau:

- **Must have (M) — Bắt buộc phải có (~60% nỗ lực):** Tập hợp tối thiểu khả thi (Minimum Viable Research/Product) tạo nên trục cốt lõi của đề tài: *Dữ liệu Giải tích chuẩn hóa $\rightarrow$ Bộ kiểm chứng & công cụ SymPy an toàn $\rightarrow$ Huấn luyện RLVR $\rightarrow$ Đánh giá tự động & Báo cáo*. Nếu thiếu bất kỳ hạng mục nào trong nhóm này, đề tài không thể chứng minh được mục tiêu nghiên cứu.
- **Should have (S) — Nên có (~20% nỗ lực):** Các hạng mục quan trọng giúp tăng mạnh chất lượng học thuật và hiệu năng thực tế của mô hình (như Cold-start SFT, sinh dữ liệu SymPy bổ sung, Multi-turn RL tự sửa lỗi, Ablation Study), nhưng hệ thống lõi vẫn vận hành được nếu phải thu gọn một phần.
- **Could have (C) — Có thể có nếu còn dư thời gian (~20% nỗ lực):** Các tính năng gia tăng trải nghiệm trực quan, mở rộng kiểm thử đa ngôn ngữ hoặc đóng gói triển khai; sẽ bị cắt giảm đầu tiên nếu tiến độ RL gặp trễ.
- **Won't have (W) — Không thực hiện trong giai đoạn này (0% nỗ lực):** Các hạng mục vượt quá phạm vi đề tài đã chốt ở [01-project-scope.md](./01-project-scope.md) hoặc không khả thi với phần cứng và thời gian của nhóm.

### Thống kê tổng quan

| Nhóm MoSCoW | Số lượng hạng mục | Tỷ lệ hạng mục | Phân bổ nỗ lực dự kiến |
|---|---:|---:|---:|
| **Must have (M)** | 13 | 48,1% | ~60% |
| **Should have (S)** | 5 | 18,5% | ~20% |
| **Could have (C)** | 4 | 14,8% | ~20% (dự phòng/mở rộng) |
| **Won't have (W)** | 5 | 18,5% | 0% (ngoài phạm vi kỳ này) |
| **Tổng cộng** | **27** | **100%** | **100%** |

---

## 2. Bảng tổng hợp phân loại MoSCoW (Toàn bộ 27 hạng mục)

| Mã | Tên hạng mục | Nhóm phân hệ | Phân loại MoSCoW | Độ ưu tiên |
|---|---|---|---|---|
| `REQ-01` | Thu thập và lọc dữ liệu Giải tích một biến | Dữ liệu | **Must have** | P0 |
| `REQ-02` | Chuẩn hóa định dạng bài toán và đáp án LaTeX | Dữ liệu | **Must have** | P0 |
| `REQ-03` | Bộ sinh bài toán Giải tích tự động bằng SymPy (Synthetic Generator) | Dữ liệu | **Should have** | P1 |
| `REQ-04` | Tập dữ liệu kiểm thử song ngữ Anh–Việt | Dữ liệu | **Could have** | P2 |
| `REQ-05` | Mở rộng dữ liệu Giải tích nhiều biến nâng cao & PTVP cấp cao | Dữ liệu | **Won't have** | — |
| `REQ-06` | Hỗ trợ đầu vào hình ảnh công thức toán (OCR / Multimodal) | Dữ liệu / Giao diện | **Won't have** | — |
| `REQ-07` | Module chuyển đổi LaTeX sang biểu thức SymPy | Tính toán ký hiệu | **Must have** | P0 |
| `REQ-08` | Bộ kiểm chứng tương đương ký hiệu (Symbolic Equivalence Verifier) | Tính toán ký hiệu | **Must have** | P0 |
| `REQ-09` | Công cụ thực thi tính toán ký hiệu cho LLM (SymPy Tool-use) | Tính toán ký hiệu | **Must have** | P0 |
| `REQ-10` | Cơ chế cô lập Sandbox và giới hạn tài nguyên thực thi | Tính toán ký hiệu | **Must have** | P0 |
| `REQ-11` | Tích hợp bộ chứng minh định lý hình thức Lean 4 | Tính toán ký hiệu | **Won't have** | — |
| `REQ-12` | Thiết lập mô hình nền (Baseline LLM) và đánh giá ban đầu | Mô hình & RL | **Must have** | P0 |
| `REQ-13` | Tinh chỉnh có giám sát khởi tạo (Cold-start SFT với LoRA/QLoRA) | Mô hình & RL | **Should have** | P1 |
| `REQ-14` | Thiết kế hàm phần thưởng đa thành phần (Reward Function) | Mô hình & RL | **Must have** | P0 |
| `REQ-15` | Quy trình huấn luyện Học tăng cường kiểm chứng được (RLVR - GRPO/PPO) | Mô hình & RL | **Must have** | P0 |
| `REQ-16` | Mô hình phần thưởng theo quá trình (Process Reward Model - PRM) | Mô hình & RL | **Could have** | P2 |
| `REQ-17` | Học tăng cường đa lượt tương tác công cụ (Multi-turn Tool-integrated RL) | Mô hình & RL | **Should have** | P1 |
| `REQ-18` | Tiền huấn luyện LLM từ đầu (Pre-training from scratch) chuyên toán | Mô hình & RL | **Won't have** | — |
| `REQ-19` | Pipeline đánh giá tự động đa chỉ số | Đánh giá | **Must have** | P0 |
| `REQ-20` | Nghiên cứu cắt bỏ (Ablation Study) các thành phần | Đánh giá | **Should have** | P1 |
| `REQ-21` | Phân tích định tính lỗi và nghiên cứu tình huống | Đánh giá | **Should have** | P1 |
| `REQ-22` | Đảm bảo khả năng tái lập và theo dõi thực nghiệm (Reproducibility) | Hạ tầng | **Must have** | P0 |
| `REQ-23` | Giao diện Web Demo tương tác (Gradio / Streamlit) | Triển khai | **Could have** | P2 |
| `REQ-24` | Đóng gói dịch vụ REST API (FastAPI + Docker) | Triển khai | **Could have** | P2 |
| `REQ-25` | Nền tảng SaaS đa người dùng, phân quyền và thanh toán | Triển khai | **Won't have** | — |
| `REQ-26` | Tài liệu kỹ thuật và hướng dẫn sử dụng mã nguồn | Tài liệu | **Must have** | P0 |
| `REQ-27` | Báo cáo khoa học tổng kết và Slide bảo vệ đồ án | Tài liệu | **Must have** | P0 |

---

## 3. Phân tích chi tiết từng nhóm MoSCoW

### 3.1. Must have (M) — 13 hạng mục bắt buộc

Đây là xương sống của đề tài; thiếu một hạng mục sẽ làm gãy chuỗi **Dữ liệu $\rightarrow$ Tính toán ký hiệu $\rightarrow$ Học tăng cường $\rightarrow$ Đánh giá**.

1. **`REQ-01` Thu thập và lọc dữ liệu Giải tích một biến:** Không có dữ liệu sạch chuyên Giải tích thì không có bài toán để huấn luyện và đo kiểm.
2. **`REQ-02` Chuẩn hóa định dạng bài toán và đáp án LaTeX:** Đáp án chuẩn phải có cấu trúc nhất quán (`\boxed{...}`) thì bộ verifier mới chấm thưởng chính xác được.
3. **`REQ-07` Module chuyển đổi LaTeX sang biểu thức SymPy:** Cầu nối bắt buộc để máy tính hiểu được biểu thức toán học mà LLM sinh ra bằng LaTeX.
4. **`REQ-08` Bộ kiểm chứng tương đương ký hiệu (Symbolic Equivalence Verifier):** Thành phần quyết định của RLVR — đảm bảo phần thưởng phản ánh đúng bản chất toán học thay vì so khớp chuỗi cứng nhắc.
5. **`REQ-09` Công cụ thực thi tính toán ký hiệu cho LLM (SymPy Tool-use):** Hiện thực hóa vế *"Tính toán ký hiệu"* trong tên đề tài, giúp LLM ủy thác phép tính đạo hàm/tích phân/giới hạn cho SymPy.
6. **`REQ-10` Cơ chế cô lập Sandbox và giới hạn tài nguyên thực thi:** Yêu cầu an toàn sống còn; trong RL mô hình sinh hàng nghìn lượt rollout mỗi epoch, chỉ một biểu thức treo máy hoặc mã lỗi không được chặn sẽ làm sập toàn bộ quá trình train.
7. **`REQ-12` Thiết lập mô hình nền (Baseline LLM) và đánh giá ban đầu:** Bắt buộc phải có điểm mốc trước huấn luyện để chứng minh hiệu quả cải thiện của phương pháp đề xuất.
8. **`REQ-14` Thiết kế hàm phần thưởng đa thành phần (Outcome + Format Reward):** Nếu không có hàm thưởng chuẩn xác và chống lách luật (reward hacking), thuật toán RL sẽ không học được lập luận đúng.
9. **`REQ-15` Quy trình huấn luyện Học tăng cường kiểm chứng được (RLVR - GRPO/PPO):** Trái tim của vế *"Học tăng cường"* trong đề tài; tối ưu năng lực lập luận của LLM dựa trên tín hiệu kiểm chứng ký hiệu.
10. **`REQ-19` Pipeline đánh giá tự động đa chỉ số:** Đảm bảo đo lường khách quan `Pass@1`, tỷ lệ lỗi công cụ và so sánh công bằng giữa các mô hình.
11. **`REQ-22` Đảm bảo khả năng tái lập và theo dõi thực nghiệm:** Trong nghiên cứu ML/RL, quản lý config, seed và log là bắt buộc để kiểm chứng kết quả và gỡ lỗi khi RL mất ổn định.
12. **`REQ-26` Tài liệu kỹ thuật và hướng dẫn sử dụng mã nguồn:** Đảm bảo mã nguồn bàn giao có thể cài đặt và vận hành được bởi người khác.
13. **`REQ-27` Báo cáo khoa học tổng kết và Slide bảo vệ đồ án:** Sản phẩm học thuật bắt buộc để hoàn thành môn học CSE392.

---

### 3.2. Should have (S) — 5 hạng mục nên có

Những hạng mục này tạo chiều sâu nghiên cứu và độ tin cậy cao cho kết quả, nên ưu tiên thực hiện ngay sau khi vòng lặp lõi `Must have` chạy thông suốt:

1. **`REQ-03` Bộ sinh bài toán Giải tích tự động bằng SymPy:** Dữ liệu Giải tích công khai chất lượng cao có giới hạn; bộ sinh bằng SymPy giúp mở rộng quy mô tập train RL mà chi phí gán nhãn bằng 0. *(Nếu thiếu: vẫn chạy được với tập dữ liệu lọc ở `REQ-01`, nhưng mô hình có thể ít đa dạng bài toán hơn).*
2. **`REQ-13` Tinh chỉnh có giám sát khởi tạo (Cold-start SFT):** Các LLM gốc thường chưa quen cú pháp gọi SymPy theo chuẩn riêng; SFT nhẹ giúp RL hội tụ nhanh và ít tốn rollout vô ích hơn. *(Nếu thiếu: vẫn có thể dùng prompt few-shot đưa thẳng vào RL, nhưng tỷ lệ lỗi format giai đoạn đầu sẽ cao hơn).*
3. **`REQ-17` Học tăng cường đa lượt tương tác công cụ (Multi-turn Tool-integrated RL):** Giúp LLM không chỉ gọi SymPy một lần rồi dừng, mà biết đọc thông báo lỗi của SymPy để tự sửa biểu thức và thử lại. *(Nếu thiếu: dùng mô hình gọi SymPy đơn lượt `REQ-09` vẫn đáp ứng yêu cầu cốt lõi).*
4. **`REQ-20` Nghiên cứu cắt bỏ (Ablation Study) các thành phần:** Rất quan trọng về mặt khoa học để tách bạch tác động của riêng RL so với riêng SymPy Tool. *(Nếu thiếu thời gian: tối thiểu vẫn có so sánh Baseline vs RL + SymPy từ `REQ-12` và `REQ-19`).*
5. **`REQ-21` Phân tích định tính lỗi và nghiên cứu tình huống:** Làm rõ nguyên nhân thất bại còn tồn đọng và hướng cải tiến, nâng cao giá trị thuyết phục của báo cáo.

---

### 3.3. Could have (C) — 4 hạng mục có thể bổ sung

Chỉ triển khai khi các hạng mục **Must have** và **Should have** đã ổn định trước mốc tuần 9–10:

1. **`REQ-04` Tập dữ liệu kiểm thử song ngữ Anh–Việt:** Giúp kiểm tra khả năng giải đề Giải tích tiếng Việt cho sinh viên Việt Nam, mang tính giá trị cộng thêm nếu nhóm hoàn tất sớm phần cốt lõi tiếng Anh.
2. **`REQ-16` Mô hình phần thưởng theo quá trình (Process Reward Model - PRM):** Chấm điểm từng bước trung gian giúp giảm trường hợp "đoán đúng đáp số nhưng lập luận sai"; tuy nhiên xây dựng dữ liệu gán nhãn từng bước và chạy PRM tốn nhiều VRAM và công sức.
3. **`REQ-23` Giao diện Web Demo tương tác (Gradio / Streamlit):** Rất hữu ích khi thuyết trình bảo vệ để hội đồng thấy trực tiếp mô hình suy luận và gọi SymPy theo thời gian thực, nhưng không ảnh hưởng đến kết quả nghiên cứu định lượng nếu chạy qua CLI.
4. **`REQ-24` Đóng gói dịch vụ REST API (FastAPI + Docker):** Thuận tiện cho việc tái sử dụng và tích hợp hệ thống về sau, nhưng không bắt buộc cho mục tiêu thực nghiệm nghiên cứu.

---

### 3.4. Won't have (W) — 5 hạng mục loại trừ trong kỳ này

Các hạng mục này được chủ động đưa vào nhóm **Won't have** nhằm chống phình phạm vi (*scope creep*) và giữ vững cam kết hoàn thành đúng hạn:

1. **`REQ-05` Mở rộng Giải tích nhiều biến nâng cao & PTVP cấp cao:** Độ phức tạp chuyển đổi LaTeX và kiểm chứng tương đương cho tích phân mặt/đường hay hệ PTVP vượt xa khả năng xử lý ổn định của bộ parser phổ thông trong 12 tuần.
2. **`REQ-06` Hỗ trợ đầu vào hình ảnh công thức toán (OCR / Multimodal):** Là một bài toán thị giác máy tính (Vision-Language) độc lập; việc ghép OCR sẽ làm phân tán nguồn lực khỏi trọng tâm *Lập luận toán bằng RL + Tính toán ký hiệu*.
3. **`REQ-11` Tích hợp bộ chứng minh định lý hình thức Lean 4:** Lean 4 đòi hỏi kho dữ liệu Mathlib đồ sộ, ngữ pháp chứng minh hình thức riêng biệt và thuộc một hướng nghiên cứu khác (*Formal Math*) so với tính toán ký hiệu SymPy.
4. **`REQ-18` Tiền huấn luyện LLM từ đầu (Pre-training from scratch):** Bất khả thi về tài nguyên tính toán và dữ liệu đối với quy mô đồ án sinh viên (1–2 GPU).
5. **`REQ-25` Nền tảng SaaS đa người dùng, phân quyền và thanh toán:** Thuộc bài toán phát triển sản phẩm thương mại (Web/Backend Engineering), không đóng góp vào mục tiêu nâng cao năng lực lập luận của LLM.

---

## 4. Lộ trình thực hiện đề xuất theo thứ tự MoSCoW (12 tuần)

- **Giai đoạn 1 (Tuần 1–3) — Nền tảng dữ liệu & Bộ ký hiệu (Must have):**
  - Hoàn thành `REQ-01`, `REQ-02`, `REQ-07`, `REQ-08`, `REQ-09`, `REQ-10`, `REQ-22`.
  - Mục tiêu chốt chặn: Bộ SymPy Verifier & Sandbox vượt qua toàn bộ unit test; sẵn sàng tập dữ liệu chuẩn.
- **Giai đoạn 2 (Tuần 4–6) — Baseline, SFT & Pipeline RLVR (Must + Should):**
  - Hoàn thành `REQ-12`, `REQ-14`, `REQ-15`, `REQ-19` (Must) và tích hợp `REQ-13`, `REQ-03` (Should) nếu tiến độ thuận lợi.
  - Mục tiêu chốt chặn: Chạy thành công vòng huấn luyện RL (GRPO/PPO) + SymPy và có điểm chuẩn so sánh ban đầu.
- **Giai đoạn 3 (Tuần 7–9) — Tối ưu RL, Mở rộng & Thực nghiệm sâu (Should + Could):**
  - Thực hiện `REQ-17`, `REQ-20`, `REQ-21` (Should).
  - Nếu đạt mốc sớm, bổ sung `REQ-23` (Web Demo), `REQ-04` (Test tiếng Việt) hoặc thử nghiệm `REQ-16` / `REQ-24` (Could).
- **Giai đoạn 4 (Tuần 10–12) — Hoàn thiện tài liệu & Bảo vệ (Must have):**
  - Đóng băng mã nguồn, chạy kiểm chứng tái lập lần cuối (`REQ-22`, `REQ-19`).
  - Hoàn thành `REQ-26`, `REQ-27`.

---

## 5. Ma trận rủi ro liên quan đến phạm vi MoSCoW

| Rủi ro | Mức độ | Liên quan | Biện pháp kiểm soát |
|---|---|---|---|
| Quá trình RLVR không hội tụ hoặc xảy ra reward hacking | Cao | `REQ-14`, `REQ-15` | Khởi tạo bằng Cold-start SFT (`REQ-13`), kiểm tra kỹ log rollout ở quy mô nhỏ trước khi chạy toàn bộ tập train. |
| Parser `latex2sympy` chấm sai (false negative) các biểu thức đúng | Cao | `REQ-07`, `REQ-08` | Chuẩn hóa LaTeX đầu vào (`REQ-02`), bổ sung kiểm tra giá trị số ngẫu nhiên làm lớp dự phòng khi `simplify` thất bại. |
| Mã SymPy do LLM sinh gây treo hoặc tràn RAM khi chạy RL | Trung bình | `REQ-10` | Bắt buộc sandbox tiến trình con + timeout cứng 2–5 giây và chặn thư viện hệ thống trước khi chạy RL. |
| Trễ tiến độ do tập trung vào giao diện hoặc tính năng phụ | Trung bình | `REQ-23`, `REQ-24` | Tuân thủ nghiêm kỷ luật MoSCoW: chỉ làm nhóm **Could have** sau khi toàn bộ nhóm **Must have** đã hoàn tất và có kết quả thực nghiệm. |
