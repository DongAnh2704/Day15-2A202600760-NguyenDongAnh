# TRACK DECISION MEMO (Day 15)

* **Họ tên:** Nguyễn Đông Anh
* **Mã số học viên (MSHV):** 2A202600760
* **Pathway:** **Pathway A - Tìm / chuyển việc**

---

### 1. ĐỊNH HƯỚNG ROLES VÀ KỸ NĂNG MỤC TIÊU

Dựa trên khảo sát các bản mô tả công việc (JD) thực tế trên thị trường tuyển dụng công nghệ:

* **Job 1: AI Product Manager (Hướng sản phẩm)**
  * **Kỹ năng cần:** Định khung bài toán (Problem framing), định nghĩa success metric & tiêu chí đánh giá mô hình, tính toán ROI & business case, thiết kế trải nghiệm người dùng trust/UX cho các sản phẩm AI.
* **Job 2: AI Data/Infrastructure Engineer (Hướng hạ tầng)**
  * **Kỹ năng cần:** Xây dựng platform và hạ tầng vận hành backend hệ thống AI production, quản lý CLI/Docker/CI, tư duy SLA/SLO/FinOps, tích hợp kiến trúc lakehouse/vector store.
* **Job 3: AI Engineer (Hướng kỹ thuật chuyên sâu)**
  * **Kỹ năng cần:** Phát triển Agent và hệ thống LLM phức tạp production-grade, xây dựng kiến trúc multi-agent, GraphRAG, tinh chỉnh mô hình fine-tuning/alignment (LoRA/QLoRA), thiết kế hệ thống eval & guardrails.

---

### 2. ĐỐI CHIẾU BẢN THÂN (Từ kết quả thực hành tại Phase 1)

* **Những việc và sản phẩm (Artifacts) đã làm được:**
  * Tham gia xây dựng các bài toán cơ bản về xử lý dữ liệu và prompt engineering ở chặng đầu.
  * Thực hành kết nối gọi hàm trong kiến trúc ReAct (Tool calling) và thử nghiệm mô hình RAG (Retrieval-Augmented Generation).
  * Triển khai code giao diện Flutter minh họa dòng tiền/gói vay (gọi API, render UI chính xác, xử lý các thành phần giao diện động nút cộng/trừ hình tròn, nút bấm gán đáy màn hình sử dụng layout Stack/Align).
* **Loại công việc tối ưu cho bạn nguồn năng lượng cao nhất:**
  * Bạn thích tập trung xử lý nhanh, gọn, sạch phần **UI/UX logic** và các tính năng tương tác thực tế hiển thị trên màn hình.
  * Bạn có xu hướng né tránh các phần cấu hình hạ tầng DevOps hoặc các lý thuyết mô hình quá mơ hồ, nặng tính học thuật hoặc lằng nhằng về quy trình không ra ngay sản phẩm trực quan.

---

### 3. KỸ NĂNG ĐỊNH PHÁT TRIỂN TỚI & GAP LỚN NHẤT

* **Gap (Khoảng trống) lớn nhất cần bù đắp:** Kỹ năng đóng gói sản phẩm đầu-cuối (End-to-End). Kết nối mượt mà phần giao diện UI của bạn với hệ thống logic xử lý thông minh (AI Agent/LLM backend) phía sau thay vì chỉ làm UI tĩnh.
* **Thứ sẽ build để chứng minh sự tiến bộ:** Một ứng dụng hoàn chỉnh sử dụng giao diện bạn tối ưu, tự động gọi đến một AI Agent xử lý logic phân tích tài chính/margin theo thời gian thực.

---

### 4. QUYẾT ĐỊNH CHỌN TRACK

* **Track chọn:** **T3 - AI Engineering**.
* **Lý do chọn:** Lựa chọn này giúp bạn phát huy tối đa thế mạnh xử lý logic tính năng sản phẩm trực quan (như cách bạn làm việc với UI Flutter), đồng thời bổ sung năng lực xây dựng Agent/LLM System ở mức production-grade để tích hợp trực tiếp vào ứng dụng thực tế.
* **Track cân nhắc nhưng KHÔNG chọn:** **T2 - Data & Infrastructure**.
  * **Lý lẽ mạnh nhất của T2:** Nhu cầu hạ tầng platform rất lớn và có tính ổn định cao.
  * **Lý do không chọn:** Khối lượng công việc DevOps/Hạ tầng quá nặng về cấu hình hệ thống lệnh CLI/Docker, ít sinh ra các sản phẩm hiển thị trực quan "đẹp" ngay để demo, không khớp với sở thích tối ưu trải nghiệm và tính năng trực diện của bạn.
* **Dấu hiệu sẽ khiến bạn phải xem lại lựa chọn sau 6 tháng:** Nếu bạn sa đà quá sâu vào nghiên cứu thuật toán, đọc paper lý thuyết quá nặng mà rời xa nhu cầu xây dựng sản phẩm/tính năng thực tế hoặc tiến độ làm sản phẩm bị chậm.

---

### 5. ĐỊNH HƯỚNG VÀ CHUẨN BỊ TIẾP THEO

1. **Định hướng tiếp theo:** Tập trung học kỹ cách xây dựng API kết nối (kiến trúc Agent nâng cao, RAG) để làm cầu nối đưa dữ liệu thông minh lên giao diện người dùng.
2. **Thứ cần chuẩn bị:** Chuẩn bị các mock-API hoặc framework hỗ trợ (như LangChain, FastAPI) kết hợp với các dự án UI sẵn có để luyện tập tích hợp liên tục.