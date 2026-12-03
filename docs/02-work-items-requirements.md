# 02. Danh sách Hạng mục công việc và Yêu cầu (Work Items & Requirements)

Tài liệu này liệt kê toàn bộ **27 hạng mục công việc và yêu cầu** (`REQ-01` đến `REQ-27`) liên quan đến đề tài *"Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu"*. Danh sách bao gồm cả các hạng mục lõi, các hạng mục mở rộng nâng cao và các hạng mục tiềm năng thường được cân nhắc trong bài toán này để làm đầu vào cho bước phân loại **MoSCoW** ở tài liệu tiếp theo.

---

## Quy ước phân loại
- **Loại hạng mục:**
  - **Công việc kỹ thuật (Work Item):** Tác vụ nghiên cứu, xử lý dữ liệu, huấn luyện, thực nghiệm, tài liệu.
  - **Yêu cầu chức năng (Functional Requirement):** Tính năng hoặc năng lực xử lý trực tiếp của hệ thống/mô hình.
  - **Yêu cầu phi chức năng (Non-functional Requirement):** Tính chất về an toàn, hiệu năng, khả năng tái lập, đóng gói.

---

## Nhóm A: Dữ liệu và Chuẩn hóa bài toán Giải tích

| Mã | Tên hạng mục / yêu cầu | Loại | Mô tả chi tiết | Tiêu chí hoàn thành (Acceptance Criteria) |
|---|---|---|---|---|
| **REQ-01** | Thu thập và lọc dữ liệu Giải tích một biến | Công việc kỹ thuật | Thu thập các bài toán thuộc chủ đề Giới hạn, Đạo hàm, Tích phân, Cực trị, Chuỗi cơ bản từ các bộ dữ liệu mở (như MATH, DeepMind Mathematics hoặc tương đương), loại bỏ bài trùng lặp và bài thiếu đáp án. | Có tập dữ liệu phân chia rõ ràng `train` / `val` / `test` với tối thiểu 2.000–5.000 mẫu hợp lệ thuộc miền Giải tích. |
| **REQ-02** | Chuẩn hóa định dạng bài toán và đáp án LaTeX | Yêu cầu chức năng | Trích xuất đáp án cuối cùng về định dạng chuẩn (ví dụ `\boxed{...}`), làm sạch ký hiệu LaTeX gây nhập nhằng (`\dfrac`, khoảng trắng, hằng số tích phân `C`) để bộ kiểm chứng đọc được nhất quán. | Trên 95% đáp án mẫu trong tập `val`/`test` được trích xuất và parse thành công sang dạng chuẩn. |
| **REQ-03** | Bộ sinh bài toán Giải tích tự động bằng SymPy (Synthetic Generator) | Công việc kỹ thuật | Viết script sinh bài toán Giải tích theo mẫu (biểu thức đa thức, lượng giác, mũ, logarit) kèm đáp án ký hiệu chính xác tuyệt đối và lời giải từng bước để làm giàu dữ liệu huấn luyện RL. | Sinh được ít nhất 3.000 bài toán mới không trùng tập test, 100% có đáp án kiểm chứng bằng SymPy. |
| **REQ-04** | Tập dữ liệu kiểm thử song ngữ Anh–Việt | Công việc kỹ thuật | Biên soạn/dịch và hiệu đính một tập kiểm thử bài toán Giải tích Đại học bằng tiếng Việt để đánh giá khả năng tổng quát hóa đa ngôn ngữ của mô hình. | Có tập test tiếng Việt tối thiểu 200 bài toán được kiểm định công thức bởi thành viên nhóm. |
| **REQ-05** | Mở rộng dữ liệu Giải tích nhiều biến nâng cao & PTVP cấp cao | Công việc kỹ thuật | Thu thập và chuẩn hóa bài toán tích phân bội, tích phân đường/mặt, trường vector và phương trình vi phân cấp cao/hệ PTVP. | Có bộ dữ liệu và bộ kiểm chứng hỗ trợ miền hàm nhiều biến và biểu thức vi phân phức tạp. |
| **REQ-06** | Hỗ trợ đầu vào hình ảnh công thức toán (OCR / Multimodal) | Yêu cầu chức năng | Cho phép người dùng tải lên ảnh chụp đề bài Giải tích (in hoặc viết tay) và chuyển đổi sang LaTeX trước khi đưa vào mô hình giải. | Hệ thống nhận file ảnh và trích xuất đúng biểu thức LaTeX đầu vào để LLM xử lý. |

---

## Nhóm B: Công cụ Tính toán ký hiệu và Bộ kiểm chứng (Symbolic Engine & Verifier)

| Mã | Tên hạng mục / yêu cầu | Loại | Mô tả chi tiết | Tiêu chí hoàn thành (Acceptance Criteria) |
|---|---|---|---|---|
| **REQ-07** | Module chuyển đổi LaTeX sang biểu thức SymPy | Yêu cầu chức năng | Xây dựng bộ parser chuyển đổi chuỗi LaTeX sang đối tượng biểu thức SymPy (`latex2sympy2` / `math-verify`), xử lý các trường hợp đặc thù Giải tích (`\lim`, `\frac{d}{dx}`, `\int`, `\infty`, nghiệm nhiều giá trị). | Vượt qua bộ unit test gồm các biểu thức giải tích chuẩn với tỷ lệ parse thành công đạt mục tiêu đề ra. |
| **REQ-08** | Bộ kiểm chứng tương đương ký hiệu (Symbolic Equivalence Verifier) | Yêu cầu chức năng | Kiểm tra hai biểu thức toán học (đáp án mô hình và đáp án chuẩn) có tương đương về mặt toán học hay không thông qua rút gọn hiệu `simplify(a - b) == 0`, biến đổi lượng giác/logarit và đánh giá số tại nhiều điểm ngẫu nhiên làm lớp dự phòng. | Xử lý chính xác các dạng viết tương đương (ví dụ $\frac{1}{2}\ln\|x\|$ và $\ln\sqrt{\|x\|}$), không báo sai oan trên bộ test kiểm định. |
| **REQ-09** | Công cụ thực thi tính toán ký hiệu cho LLM (SymPy Tool-use) | Yêu cầu chức năng | Định nghĩa giao diện gọi công cụ (ví dụ thẻ `<python>` / `<sympy>` hoặc JSON tool call) để LLM có thể tính đạo hàm, tích phân, giới hạn, khai triển Taylor, giải phương trình và nhận kết quả trả về trong quá trình suy luận. | LLM gọi được SymPy qua cấu trúc chuẩn và nhận kết quả ký hiệu chính xác ghép lại vào ngữ cảnh suy luận. |
| **REQ-10** | Cơ chế cô lập Sandbox và giới hạn tài nguyên thực thi | Yêu cầu phi chức năng | Chạy mã Python/SymPy do LLM sinh ra trong tiến trình cô lập, áp đặt timeout (ví dụ 2–5 giây/lần gọi), giới hạn RAM và chặn các module hệ thống nguy hiểm (`os`, `subprocess`, `sys`, truy cập mạng/tệp). | Vòng lặp vô hạn hoặc mã độc hại bị ngắt đúng thời hạn timeout, không làm sập tiến trình huấn luyện RL. |
| **REQ-11** | Tích hợp bộ chứng minh định lý hình thức Lean 4 | Yêu cầu chức năng | Kết nối mô hình với trình kiểm tra chứng minh hình thức Lean 4 để xác minh các bài toán chứng minh định lý Giải tích (như chứng minh $\varepsilon$-$\delta$, tính hội tụ dãy/chuỗi). | Hệ thống sinh mã Lean 4 và nhận phản hồi biên dịch hợp lệ từ Lean server. |

---

## Nhóm C: Mô hình LLM, SFT và Học tăng cường (RL)

| Mã | Tên hạng mục / yêu cầu | Loại | Mô tả chi tiết | Tiêu chí hoàn thành (Acceptance Criteria) |
|---|---|---|---|---|
| **REQ-12** | Thiết lập mô hình nền (Baseline LLM) và đánh giá ban đầu | Công việc kỹ thuật | Lựa chọn 1–2 LLM mã nguồn mở cỡ 3B–7B (ví dụ Qwen2.5-Math / Llama-3), cấu hình inference (vLLM/Transformers) và đo điểm chuẩn Zero-shot / Chain-of-Thought trên tập Giải tích. | Có bảng điểm baseline rõ ràng trên tập kiểm thử trước khi tinh chỉnh. |
| **REQ-13** | Tinh chỉnh có giám sát khởi tạo (Cold-start SFT với LoRA/QLoRA) | Công việc kỹ thuật | Huấn luyện SFT nhẹ trên tập lời giải mẫu có tích hợp lời gọi công cụ SymPy để mô hình nắm vững cú pháp gọi tool và cấu trúc trình bày trước khi bước vào RL. | Mô hình sau SFT tuân thủ định dạng suy luận và gọi công cụ hợp lệ trên 90% mẫu thử. |
| **REQ-14** | Thiết kế hàm phần thưởng đa thành phần (Reward Function) | Yêu cầu chức năng | Xây dựng hàm thưởng phục vụ RL bao gồm: **Outcome Reward** (từ SymPy Verifier: đúng = +1, sai = 0) và **Format / Tool Reward** (tuân thủ thẻ suy luận, định dạng `\boxed{}`, gọi công cụ hợp lệ). | Hàm thưởng chạy ổn định theo batch, không bị reward hacking dễ nhận thấy (ví dụ xuất đáp án rỗng hoặc gian lận định dạng). |
| **REQ-15** | Quy trình huấn luyện Học tăng cường kiểm chứng được (RLVR - GRPO/PPO) | Công việc kỹ thuật | Triển khai pipeline huấn luyện RL (ưu tiên GRPO để tiết kiệm bộ nhớ Critic hoặc PPO với LoRA) tối ưu hóa chính sách sinh lời giải dựa trên phần thưởng từ SymPy Verifier. | Quá trình huấn luyện hội tụ ổn định (đường cong reward tăng, entropy không sụp đổ đột ngột) và lưu được checkpoint tốt nhất. |
| **REQ-16** | Mô hình phần thưởng theo quá trình (Process Reward Model - PRM) | Công việc kỹ thuật | Huấn luyện hoặc tích hợp mô hình chấm điểm từng bước suy luận trung gian (step-by-step verification) thay vì chỉ chấm đáp án cuối cùng. | PRM đánh giá được độ hợp lý từng bước biến đổi và tích hợp vào quy trình chọn lọc/huấn luyện RL. |
| **REQ-17** | Học tăng cường đa lượt tương tác công cụ (Multi-turn Tool-integrated RL) | Yêu cầu chức năng | Cho phép mô hình thực hiện nhiều vòng gọi SymPy trong cùng một quỹ đạo (trajectory) RL; khi SymPy báo lỗi cú pháp hoặc kết quả bất thường, mô hình tự điều chỉnh ở lượt tiếp theo. | Mô hình có khả năng tự sửa lỗi tính toán/cú pháp công cụ trong tối đa $N$ lượt tương tác (ví dụ $N=3$) và được tối ưu trực tiếp qua RL. |
| **REQ-18** | Tiền huấn luyện LLM từ đầu (Pre-training from scratch) chuyên toán | Công việc kỹ thuật | Tự thu thập corpus toán học hàng chục tỷ token và huấn luyện kiến trúc Transformer từ trọng số khởi tạo ngẫu nhiên. | Có checkpoint LLM tiền huấn luyện mới hoàn toàn do nhóm tự train. |

---

## Nhóm D: Đánh giá, Kiểm thử và Phân tích thực nghiệm

| Mã | Tên hạng mục / yêu cầu | Loại | Mô tả chi tiết | Tiêu chí hoàn thành (Acceptance Criteria) |
|---|---|---|---|---|
| **REQ-19** | Pipeline đánh giá tự động đa chỉ số | Yêu cầu chức năng | Xây dựng kịch bản đánh giá tự động đo các chỉ số: `Pass@1`, `Majority@k` (nếu lấy mẫu nhiều lần), tỷ lệ lỗi định dạng/gọi SymPy (`Tool Error Rate`), và thời gian suy luận trung bình. | Chạy một lệnh duy nhất xuất ra bảng kết quả JSON/CSV và bảng tổng hợp so sánh các mô hình. |
| **REQ-20** | Nghiên cứu cắt bỏ (Ablation Study) các thành phần | Công việc kỹ thuật | Thực nghiệm so sánh có kiểm soát giữa các cấu hình: (1) Base CoT, (2) Base + SymPy Tool, (3) SFT + SymPy, (4) RL (GRPO) thuần CoT, (5) RL (GRPO) + SymPy Tool. | Có bảng số liệu định lượng chứng minh đóng góp riêng biệt của RL và của Tính toán ký hiệu. |
| **REQ-21** | Phân tích định tính lỗi và nghiên cứu tình huống (Error & Case Analysis) | Công việc kỹ thuật | Thống kê và phân loại các lỗi điển hình của mô hình trước và sau RL (lỗi hiểu đề, lỗi biến đổi đại số, lỗi chuyển đổi LaTeX-SymPy, lỗi không gọi công cụ khi cần) kèm ví dụ minh họa. | Có mục phân tích lỗi chi tiết kèm ví dụ đối chiếu cụ thể trong báo cáo cuối kỳ. |

---

## Nhóm E: Hạ tầng, Tái lập và Giao diện/Triển khai

| Mã | Tên hạng mục / yêu cầu | Loại | Mô tả chi tiết | Tiêu chí hoàn thành (Acceptance Criteria) |
|---|---|---|---|---|
| **REQ-22** | Đảm bảo khả năng tái lập và theo dõi thực nghiệm (Reproducibility) | Yêu cầu phi chức năng | Quản lý tham số qua file cấu hình (YAML/JSON), cố định random seed, ghi log huấn luyện (TensorBoard hoặc Weights & Biases) và chuẩn hóa file phụ thuộc (`requirements.txt` / `pyproject.toml`). | Thành viên khác hoặc giảng viên có thể chạy lại bước đánh giá/huấn luyện từ file cấu hình chuẩn. |
| **REQ-23** | Giao diện Web Demo tương tác (Gradio / Streamlit) | Yêu cầu chức năng | Xây dựng giao diện web đơn giản cho phép nhập đề bài Giải tích (hỗ trợ hiển thị công thức toán MathJax/KaTeX), xem quá trình suy luận từng bước và các lệnh SymPy mô hình đã gọi. | Ứng dụng web chạy cục bộ ổn định, giải và hiển thị kết quả trực quan trong thời gian hợp lý. |
| **REQ-24** | Đóng gói dịch vụ REST API (FastAPI + Docker) | Yêu cầu phi chức năng | Đóng gói mô hình suy luận và sandbox SymPy thành REST API chuẩn OpenAPI trong container Docker để tích hợp vào hệ thống học tập bên ngoài. | Có `Dockerfile`, endpoint `/solve` nhận đề bài và trả JSON gồm lời giải + đáp án đã kiểm chứng. |
| **REQ-25** | Nền tảng SaaS đa người dùng, phân quyền và thanh toán | Yêu cầu chức năng | Xây dựng ứng dụng web hoàn chỉnh có đăng nhập, quản lý tài khoản sinh viên/giảng viên, lưu lịch sử dài hạn trên CSDL, giới hạn hạn mức và cổng thanh toán. | Hệ thống vận hành đa người dùng trên môi trường production với đầy đủ xác thực và thanh toán. |

---

## Nhóm F: Tài liệu và Báo cáo đồ án

| Mã | Tên hạng mục / yêu cầu | Loại | Mô tả chi tiết | Tiêu chí hoàn thành (Acceptance Criteria) |
|---|---|---|---|---|
| **REQ-26** | Tài liệu kỹ thuật và hướng dẫn sử dụng mã nguồn | Công việc kỹ thuật | Viết tài liệu mô tả kiến trúc tổng thể, sơ đồ luồng dữ liệu/học tăng cường, hướng dẫn cài đặt môi trường, chuẩn bị dữ liệu và chạy huấn luyện/đánh giá. | File `README.md` và các tài liệu hướng dẫn đầy đủ, rõ ràng, không có liên kết hỏng. |
| **REQ-27** | Báo cáo khoa học tổng kết và Slide bảo vệ đồ án | Công việc kỹ thuật | Tổng hợp cơ sở lý thuyết (RLVR, GRPO, Symbolic Computation), phương pháp đề xuất, kết quả thực nghiệm, bàn luận hạn chế và chuẩn bị slide thuyết trình bảo vệ trước hội đồng. | Hoàn thiện báo cáo (PDF/Markdown) và bộ slide trình bày đầy đủ nội dung theo yêu cầu môn học. |
