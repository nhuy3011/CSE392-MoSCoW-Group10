# 01. Lựa chọn đề tài và Xác định phạm vi dự án (Project Scope)

## 1. Thông tin chung
- **Tên đề tài (Tiếng Việt):** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu
- **Tên đề tài (Tiếng Anh):** *Enhancing Calculus Mathematical Reasoning of Large Language Models via Reinforcement Learning and Symbolic Computation*
- **Quy mô nhóm & Tài nguyên dự kiến:** 4–5 thành viên; hạ tầng tính toán mức phòng thí nghiệm/nghiên cứu sinh viên (1–2 GPU VRAM 24GB–80GB), ưu tiên mô hình ngôn ngữ lớn (LLM) mã nguồn mở cỡ vừa (3B–7B tham số) kết hợp tinh chỉnh tiết kiệm tham số (LoRA/QLoRA).

---

## 2. Đặt vấn đề và Động lực nghiên cứu (Problem Statement & Motivation)

Các mô hình ngôn ngữ lớn (LLM) hiện đại đã đạt nhiều tiến bộ trong suy luận ngôn ngữ tự nhiên, nhưng vẫn bộc lộ những hạn chế rõ rệt khi giải các bài toán **Giải tích (Calculus)** nhiều bước:

1. **Ảo giác tính toán (Calculation Hallucination):** LLM sinh văn bản theo xác suất nên dễ mắc lỗi ở các phép biến đổi biểu thức đại số, tính đạo hàm hàm hợp, nguyên hàm từng phần, khử dạng vô định của giới hạn hoặc đơn giản hóa phân thức.
2. **Sai số tích lũy qua nhiều bước suy luận:** Chỉ một nhầm lẫn dấu hoặc hệ số ở bước trung gian sẽ dẫn đến kết quả cuối cùng sai hoàn toàn, dù hướng tiếp cận ban đầu đúng.
3. **Giới hạn của việc chỉ dùng bộ tính toán ký hiệu đơn lẻ:** Các hệ thống tính toán đại số máy tính (CAS) như **SymPy** cho kết quả chính xác tuyệt đối về mặt ký hiệu, nhưng không thể tự đọc hiểu đề bài ngôn ngữ tự nhiên, lập chiến lược giải bài phức tạp, hay giải thích trực quan từng bước cho người học.

**Giải pháp đề xuất:** Kết hợp **Học tăng cường với phần thưởng kiểm chứng được (RLVR — Reinforcement Learning with Verifiable Rewards)** và **Tính toán ký hiệu (Symbolic Computation)**:
- **SymPy đóng vai trò kép:**
  1. *Công cụ thực thi (Symbolic Tool):* Cho phép LLM gọi hàm kiểm tra hoặc tính các phép toán ký hiệu chính xác trong lúc suy luận.
  2. *Bộ kiểm chứng phần thưởng (Symbolic Verifier):* Tự động kiểm tra tính tương đương toán học giữa đáp án mô hình sinh ra và đáp án chuẩn để cấp tín hiệu thưởng (reward) tin cậy cho quá trình học tăng cường (GRPO/PPO).

---

## 3. Mục tiêu dự án (Project Objectives)

1. **Chuẩn hóa dữ liệu Giải tích:** Xây dựng tập dữ liệu huấn luyện và kiểm thử các bài toán Giải tích có đáp án biểu diễn bằng LaTeX chuẩn hóa, kiểm chứng được bằng máy.
2. **Xây dựng cầu nối Tính toán ký hiệu an toàn:** Thiết kế bộ chuyển đổi LaTeX $\leftrightarrow$ SymPy, bộ kiểm chứng tương đương biểu thức toán học và môi trường sandbox thực thi mã SymPy an toàn.
3. **Huấn luyện LLM bằng Học tăng cường:** Áp dụng Học tăng cường (GRPO/PPO) kết hợp phần thưởng từ bộ kiểm chứng ký hiệu (và tùy chọn khởi tạo SFT) để nâng cao độ chính xác lập luận Giải tích.
4. **Đánh giá thực nghiệm định lượng & định tính:** So sánh khách quan mô hình trước và sau huấn luyện trên các chỉ số độ chính xác (Pass@1), tỷ lệ lỗi công cụ và phân tích các dạng sai sót.

---

## 4. Phạm vi trong dự án (In-Scope)

Các thành phần sau nằm trong phạm vi thực hiện của dự án:

- **Phạm vi kiến thức Giải tích:**
  - Giới hạn hàm số và tính liên tục (Limits & Continuity).
  - Đạo hàm, vi phân và ứng dụng đạo hàm (cực trị, đơn điệu, quy tắc L'Hôpital).
  - Tích phân bất định, tích phân xác định và ứng dụng cơ bản (diện tích, thể tích đơn giản).
  - Chuỗi số cơ bản và phương trình vi phân cấp 1 đơn giản (mức độ THPT nâng cao & Đại học năm nhất).
- **Ngôn ngữ & Định dạng dữ liệu:**
  - Bài toán dạng văn bản kết hợp công thức toán học **LaTeX** (lấy tiếng Anh học thuật làm ngôn ngữ chuẩn chính; bài toán tiếng Việt ở mức thử nghiệm mở rộng nếu đủ nguồn lực).
- **Công nghệ cốt lõi:**
  - Mô hình nền: LLM mã nguồn mở chuyên toán hoặc đa dụng cỡ 3B–7B (ví dụ: dòng Qwen2.5-Math / Llama-3).
  - Công cụ tính toán ký hiệu: Python, thư viện **SymPy** và bộ phân tích LaTeX (`latex2sympy2` / `math-verify`).
  - Phương pháp huấn luyện: Học tăng cường với phần thưởng kiểm chứng được (GRPO/PPO) trên nền tảng PyTorch / HuggingFace / TRL / veRL hoặc tương đương.
- **Sản phẩm bàn giao (Deliverables):**
  - Kho mã nguồn pipeline xử lý dữ liệu, bộ kiểm chứng SymPy, huấn luyện RL và đánh giá tự động.
  - Báo cáo thực nghiệm so sánh Baseline, SFT (nếu có) và RL + Symbolic Computation.
  - Tài liệu hướng dẫn cài đặt, tái lập kết quả và slide bảo vệ đồ án.

---

## 5. Ngoài phạm vi dự án (Out-of-Scope)

Để đảm bảo tính khả thi trong 12 tuần và phù hợp với năng lực phần cứng của nhóm, dự án **không** bao gồm:

- **Tiền huấn luyện LLM từ đầu (Pre-training from scratch):** Không tự thu thập dữ liệu web quy mô hàng nghìn tỷ token để huấn luyện mô hình nền mới.
- **Các phân môn toán ngoài Giải tích cơ sở:** Không bao phủ Hình học phẳng/không gian cần trực quan hình vẽ, Tổ hợp–Xác suất nâng cao, Lý thuyết số chuyên sâu, Đại số trừu tượng, hay Giải tích hàm/Giải tích phức nâng cao.
- **Chứng minh định lý hình thức (Formal Theorem Proving):** Không xây dựng hệ thống viết và kiểm tra chứng minh bằng Lean 4, Coq hay Isabelle.
- **Đầu vào đa phương thức (Multimodal / OCR):** Không hỗ trợ nhận dạng đề bài từ ảnh chụp, PDF scan, chữ viết tay hay giọng nói.
- **Sản phẩm thương mại quy mô lớn:** Không xây dựng nền tảng SaaS đa người dùng, hệ thống quản lý lớp học hoàn chỉnh, thanh toán hay hạ tầng phân tán quy mô công nghiệp.

---

## 6. Giả định, Ràng buộc và Tiêu chí thành công

### 6.1. Giả định & Ràng buộc
- **Tài nguyên tính toán:** Giới hạn trong 1–2 GPU nghiên cứu; bắt buộc sử dụng kỹ thuật tiết kiệm bộ nhớ (LoRA/QLoRA, gradient checkpointing, quantization khi cần).
- **An toàn thực thi:** Mã Python/SymPy do LLM sinh ra có thể chứa vòng lặp vô hạn hoặc cú pháp không an toàn, nên bắt buộc phải chạy trong môi trường cô lập (sandbox) với giới hạn thời gian (timeout) và bộ nhớ.
- **Độ tin cậy của Parser:** Biểu thức toán LaTeX có nhiều cách viết tương đương (ví dụ `\frac{1}{2}x` và `\frac{x}{2}`), đòi hỏi bước chuẩn hóa trước khi chấm thưởng RL để tránh cấp thưởng sai (false negative).

### 6.2. Tiêu chí thành công (Success Criteria)
1. **Bộ kiểm chứng ký hiệu hoạt động tin cậy:** Chuyển đổi và kiểm tra tương đương biểu thức Giải tích chính xác, không gây treo pipeline huấn luyện nhờ cơ chế timeout/sandbox.
2. **Cải thiện năng lực lập luận rõ rệt:** Mô hình huấn luyện bằng RL + Tính toán ký hiệu đạt độ chính xác (Pass@1) cao hơn mô hình Baseline tối thiểu **+10% đến +15%** trên tập kiểm thử Giải tích.
3. **Tính tái lập và minh bạch:** Toàn bộ quy trình đánh giá, cấu hình huấn luyện và kết quả thực nghiệm được ghi chép đầy đủ, có thể chạy lại để kiểm chứng.
