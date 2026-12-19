# ĐỖ HOÀNG MINH
**Sinh viên Trí tuệ Nhân tạo (K69A-AI4 — VNU-UET) | Computer Vision & Edge AI**

Hà Nội, Việt Nam | [24022399@vnu.edu.vn](mailto:24022399@vnu.edu.vn) | [LinkedIn](https://www.linkedin.com/in/do-hoang-minh-uet/) | [GitHub](https://github.com/dohoangminh-vn) | [Kaggle](https://www.kaggle.com/duahettienday)

---

## TÓM TẮT NGHỀ NGHIỆP (PROFESSIONAL SUMMARY)

Sinh viên ngành Trí tuệ Nhân tạo (lớp **K69A-AI4**), **Trường Đại học Công nghệ – Đại học Quốc gia Hà Nội (VNU-UET)**. Định hướng chuyên sâu vào **Xử lý ảnh (Computer Vision / Image Processing)** và **Edge AI**, đồng thời chủ động rèn luyện kỹ năng thực tế trên nhiều bài toán ứng dụng đa lĩnh vực (giám sát an toàn nhà xưởng, ADAS/3D Vision, Graph Machine Learning, Data Mining và triển khai hệ thống). Có kinh nghiệm thực tập AI Engineer tại **Meiko Automation** (dự án Giám sát buồn ngủ công nhân FQC) và tham gia chương trình tình nguyện giáo dục **Hyundai Jump School Vietnam (HJS07)**.

---

## KINH NGHIỆM LÀM VIỆC (WORK EXPERIENCE)

### **Công ty TNHH Meiko Automation** | Hà Nội, Việt Nam
**Thực tập sinh AI Engineer — Dự án Giám sát Buồn ngủ Công nhân FQC (Worker Drowsiness Detection)** | *03/08/2026 – 28/08/2026*
- **Bài toán giám sát an toàn lao động:** Nghiên cứu và xây dựng giải pháp thị giác máy tính phát hiện dấu hiệu mệt mỏi, mất tập trung và buồn ngủ của công nhân tại công đoạn kiểm tra chất lượng cuối (FQC — Final Quality Control) nhằm hạn chế rủi ro bỏ sót lỗi sản phẩm.
- **Thực nghiệm thuật toán & mô hình:** Ứng dụng OpenCV và các mô hình Computer Vision định vị khuôn mặt, trích xuất điểm mốc (facial landmarks), theo dõi chỉ số nhắm mắt (EAR), trạng thái ngáp và tư thế đầu (head pose) theo thời gian thực.
- **Thách thức thực tế & Triển khai:** Xử lý nhiễu trong môi trường nhà xưởng (công nhân đeo khẩu trang/mũ bảo hộ, góc camera lệch, ánh sáng biến động); đóng gói dịch vụ API với FastAPI và Docker để xử lý luồng camera liên tục.

---

## DỰ ÁN KỸ THUẬT TIÊU BIỂU (SELECTED PROJECTS)

### **Vietnamese Traffic Sign Detection (ZA Traffic 2020)** | [GitHub Repo](https://github.com/dohoangminh-vn/AIT3001.Group6.traffic.sign.detection)
*PyTorch | YOLOv8s | Faster R-CNN v2 | OpenVINO | Hydra | Weights & Biases | Streamlit*
- Đối sánh YOLOv8s và Faster R-CNN ResNet-50-FPN v2 trên 4,500 ảnh camera hành trình Việt Nam (7 lớp biển báo) với phép chia tách tuyến đường chống rò rỉ dữ liệu.
- Áp dụng image tiling (`480 px`), lọc nhãn và tối ưu NMS giúp nâng YOLOv8s Test `mAP@0.5` từ `40.49%` lên **`79.76%`** (`84.47%` Val trên nhóm biển nhỏ `<1024 px²`); triển khai demo suy luận cục bộ bằng OpenVINO + Streamlit.

### **BTS Digital Twin — Novel View Synthesis (Viettel AI Race 2026)** | [GitHub Repo](https://github.com/dohoangminh-vn/VIETTEL_AI_RACE_Problem_1)
*3D Gaussian Splatting | COLMAP | PyTorch | 3D Computer Vision*
- Xây dựng pipeline tái dựng 3D trạm BTS từ 150–300 ảnh RGB drone + COLMAP sparse reconstruction và sinh ảnh tại góc nhìn mới (*Novel View Synthesis*).
- Phân tích và tối ưu mô hình 3D Gaussian Splatting theo thang điểm tổng hợp LPIPS/SSIM/PSNR (Best Score `68.67`).

### **VN PlateAI — Vietnam License Plate Recognition System** | [GitHub Repo](https://github.com/dohoangminh-vn/BTL_AI_GROUP_5)
*YOLOv5 | OCR | Qdrant Vector DB | FastAPI | Redis | PostgreSQL | MinIO | Docker*
- Xây dựng hệ thống nhận diện biển số xe máy & ô tô Việt Nam phục vụ kiểm soát phương tiện vào/ra theo thời gian thực.
- Kết hợp FrameTracker (IoU + Centroid) giảm suy luận trùng lặp với xe dừng đỗ và Qdrant Vector DB gợi ý mờ sửa lỗi OCR; đóng gói 9 dịch vụ microservices bằng Docker Compose kèm giám sát Grafana.

### **SwingPilot — Standalone Flowpilot ADAS Vision Pipeline** | [GitHub Repo](https://github.com/dohoangminh-vn/swingpilot)
*ONNX Runtime | OpenCV | NumPy | Edge AI*
- Trích xuất độc lập pipeline thị giác từ mô hình `supercombo.onnx` (Flowpilot / Comma.ai Openpilot), loại bỏ hoàn toàn phụ thuộc CAN/Cereal/Android NDK.
- Tái tạo trực quan hóa làn đường 3D, quỹ đạo lái và định vị/cảnh báo khoảng cách xe phía trước trên nền Python thuần (`numpy`, `opencv-python`, `onnxruntime`).

### **THGNN-AML — Multi-Channel Money Laundering Detection** | [GitHub Repo](https://github.com/dohoangminh-vn/KP-PTDL_Group14)
*PyTorch | Graph Neural Networks | Polars | LightGBM | FastAPI | Streamlit | Docker*
- Xây dựng hệ thống Temporal Heterogeneous GNN phát hiện mạng lưới rửa tiền đa kênh trên IBM `HI-Small` (~5.08M cạnh) với đặc trưng nhân quả Polars không rò rỉ tương lai ($t' < t$) và CSR temporal sampler thuần PyTorch.
- Đóng gói dịch vụ chấm điểm stateful bằng FastAPI (`<15ms`) cùng giao diện điều tra trực quan bằng Streamlit.

### **XAUUSD Price Shock Mining & Early Detection** | [GitHub Repo](https://github.com/dohoangminh-vn/xauusd-shock-mining)
*CRISP-DM | Time-Series | LightGBM | TreeSHAP | Statistical Testing*
- Khai phá và phát hiện sớm biến động sốc giá vàng trên `6.82M` nến M1 quy đổi M15, thiết kế nhãn chống tự chứng minh, phân cụm hình thái shock, benchmark 5 cấp độ + TreeSHAP, kèm báo cáo LaTeX và demo tương tác.

---

## HỌC VẤN & HOẠT ĐỘNG CỘNG ĐỒNG (EDUCATION & COMMUNITY)

### **Trường Đại học Công nghệ – Đại học Quốc gia Hà Nội (VNU-UET)** | Hà Nội, Việt Nam
**Cử nhân ngành Trí tuệ Nhân tạo (Lớp K69A-AI4)** | *2024 – Hiện tại*

### **Chương trình Học bổng & Lãnh đạo Trẻ Hyundai Jump School Vietnam (HJS07)**
**Mentee & Tình nguyện viên Giáo dục (Thế hệ 7)** | *09/2026 – Hiện tại*
- Tham gia chương trình do Tập đoàn Hyundai Motor phối hợp cùng ĐHQGHN tổ chức; rèn luyện kỹ năng làm việc và nhận cố vấn định hướng nghề nghiệp từ chuyên gia.
- Trực tiếp đồng hành, giảng dạy và hỗ trợ học sinh khiếm thính tại **Trường PTCS Dân lập Dạy trẻ Câm Điếc Hà Nội** (phường Thanh Xuân, Hà Nội).

---

## KỸ NĂNG KỸ THUẬT (TECHNICAL SKILLS)

- **Ngôn ngữ lập trình:** Python, C++, C, TypeScript, SQL, Bash
- **Computer Vision & AI/ML:** PyTorch, OpenCV, YOLOv5/v8, Faster R-CNN, 3D Gaussian Splatting, ONNX Runtime, OpenVINO, Scikit-learn, LightGBM, Polars
- **Hệ thống, Backend & MLOps:** FastAPI, Docker & Docker Compose, Streamlit, Next.js, Qdrant, Redis, PostgreSQL, Weights & Biases, Hydra, Linux, Git & GitHub Actions
