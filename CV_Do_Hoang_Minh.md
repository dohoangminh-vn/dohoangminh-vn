# ĐỖ HOÀNG MINH
**Sinh viên Trí tuệ Nhân tạo (K69A-AI4 - VNU-UET) | Định hướng Xử lý ảnh & Khám phá AI Đa lĩnh vực**

📍 Hà Nội, Việt Nam | 📧 [24022399@vnu.edu.vn](mailto:24022399@vnu.edu.vn) | 💼 [LinkedIn](https://www.linkedin.com/in/do-hoang-minh-uet/) | 🐙 [GitHub](https://github.com/dohoangminh-vn) | 📊 [Kaggle](https://kaggle.com/dom587316)

---

## 🎯 TÓM TẮT NGHỀ NGHIỆP (PROFESSIONAL SUMMARY)

Sinh viên năm thứ 2 chuyên ngành Trí tuệ Nhân tạo (lớp **K69A-AI4**), **Trường Đại học Công nghệ – Đại học Quốc gia Hà Nội (VNU-UET)**. Định hướng phát triển chuyên sâu vào **Xử lý ảnh (Computer Vision / Image Processing)** và luôn mong muốn được học hỏi, thử sức ở **đa dạng lĩnh vực kỹ thuật** (Giám sát an toàn/Thị giác công nghiệp, Edge AI/ADAS, Robotics, Microservices). Có kinh nghiệm thực tập thực tế tại **Meiko Automation** (dự án Giám sát buồn ngủ công nhân FQC) và tích cực tham gia các hoạt động xã hội vì cộng đồng (**Hyundai Jump School HJS07**). Tinh thần làm việc cầu thị, chủ động tìm tòi, ưu tiên các giải pháp kỹ thuật mang tính thực tế và tối ưu hiệu năng.

---

## 💼 KINH NGHIỆM LÀM VIỆC (WORK EXPERIENCE)

### **Công ty TNHH Meiko Automation** | Hà Nội, Việt Nam
**Thực tập sinh AI Engineer — Dự án Giám sát Buồn ngủ Công nhân FQC (Worker Drowsiness Detection)** | *03/08/2026 – 28/08/2026*
- **Bài toán giám sát an toàn lao động:** Nghiên cứu và xây dựng giải pháp thị giác máy tính phát hiện dấu hiệu mệt mỏi, mất tập trung và buồn ngủ của công nhân tại công đoạn kiểm tra chất lượng cuối (FQC - Final Quality Control) nhằm hạn chế rủi ro bỏ sót lỗi sản phẩm.
- **Thực nghiệm thuật toán & mô hình:** Ứng dụng OpenCV và các mô hình Computer Vision để định vị khuôn mặt, trích xuất điểm mốc (facial landmarks), theo dõi cử động mắt (chỉ số EAR), trạng thái ngáp và hướng nhìn/tư thế đầu (head pose) trong thời gian thực.
- **Xử lý thách thức thực tế & Triển khai:** Giải quyết các bài toán nhiễu trong môi trường nhà xưởng (công nhân đeo khẩu trang/mũ bảo hộ, góc camera lệch, ánh sáng biến động); đóng gói hệ thống dưới dạng dịch vụ API với FastAPI và Docker để xử lý luồng camera liên tục.

---

## 🚀 CÁC DỰ ÁN KỸ THUẬT TIÊU BIỂU (FEATURED PROJECTS)

### **FQC — Worker Drowsiness Detection System** | Meiko Automation *(03/08/2026 – 28/08/2026)*
*Computer Vision | OpenCV | Facial Landmarks | FastAPI | Docker*
- **Mục tiêu:** Cảnh báo sớm trạng thái buồn ngủ và suy giảm tập trung của công nhân tại dây chuyền kiểm tra chất lượng cuối FQC.
- **Thực hiện & Học được:** Tiếp cận dữ liệu thực tế tại xưởng; thiết kế pipeline xử lý video trực tiếp; tính toán các chỉ số sinh trắc học hành vi (EAR/MAR, head pose) kết hợp điều kiện ràng buộc thời gian để giảm thiểu tỷ lệ cảnh báo sai (false positive); hiểu rõ quy trình giải quyết bài toán AI trong môi trường sản xuất thực tế.
- **Triển khai:** Đóng gói mô hình thành dịch vụ API với FastAPI và Docker, đảm bảo độ trễ thấp và hoạt động ổn định trên luồng camera giám sát liên tục.

### **Edge ADAS & Monocular Vision Pipeline**
*Edge AI | ONNX Runtime | OpenCV | Sensor Fusion (IMU)*
- **Mục tiêu:** Đo lường khoảng cách đến phương tiện phía trước và đưa ra cảnh báo va chạm sớm (FCW/TTC) trên thiết bị di động chỉ bằng camera thông thường.
- **Thực hiện & Học được:** Nghiên cứu bóc tách mô hình thị giác Comma.ai OpenPilot (driving model ONNX) và HybridNets; phát triển thuật toán IPM (Inverse Perspective Mapping) kết hợp cảm biến gia tốc/con quay hồi chuyển (IMU) để tự động bù góc chúc/nghiêng của xe theo thời gian thực; thử nghiệm tối ưu hóa mô hình phục vụ suy luận trên phần cứng di động/edge.

### **VN PlateAI — Vietnam License Plate Recognition System** | [GitHub Repo](https://github.com/dohoangminh-vn/BTL_AI_GROUP_5)
*Microservices Architecture | Deep Learning | Vector Search*
- **Mục tiêu:** Xây dựng hệ thống nhận diện biển số xe máy và ô tô Việt Nam hoàn chỉnh phục vụ giám sát giao thông thông minh.
- **Thực hiện & Học được:** Huấn luyện mô hình YOLOv5 cho định vị biển số và OCR ký tự; xây dựng bộ lọc FrameTracker (IoU + Centroid) giúp giảm tới 90% số lần suy luận dư thừa với xe dừng/đỗ; tích hợp Qdrant Vector DB tìm kiếm tương đồng vector để hỗ trợ sửa lỗi đọc OCR.
- **Kiến trúc hệ thống:** Triển khai theo kiến trúc microservices (FastAPI, Redis Queue, RQ Worker, PostgreSQL, MinIO, Docker) với độ trễ phản hồi 100-200ms.

### **Micromouse Autonomous Simulator & Control** | [GitHub Repo](https://github.com/dohoangminh-vn/Micromouse)
*Robotics | Algorithms | Embedded C++*
- **Mục tiêu:** Mô phỏng và điều khiển robot tự hành tìm đường trong mê cung chưa biết trước địa hình.
- **Thực hiện & Học được:** Cài đặt thuật toán Floodfill tối ưu hóa lộ trình di chuyển thời gian thực; lập trình vi điều khiển C++/Arduino để đồng bộ thuật toán với chuyển động cơ học của robot.

---

## 🎓 HỌC VẤN & HOẠT ĐỘNG XÃ HỘI (EDUCATION & COMMUNITY)

### **Trường Đại học Công nghệ – Đại học Quốc gia Hà Nội (VNU-UET)** | Hà Nội, Việt Nam
**Cử nhân ngành Trí tuệ Nhân tạo (Lớp K69A-AI4)** | *2024 – Hiện tại*

### **Chương trình Học bổng & Lãnh đạo Trẻ Hyundai Jump School Vietnam (HJS07)**
**Mentee & Tình nguyện viên Giáo dục (Thế hệ 7)** | *09/2026 – Hiện tại*
- Tham gia chương trình do Tập đoàn Hyundai Motor phối hợp cùng ĐHQGHN tổ chức; rèn luyện kỹ năng mềm, tư duy phụng sự xã hội và nhận cố vấn định hướng nghề nghiệp từ các chuyên gia.
- **Đóng góp cộng đồng:** Trực tiếp tham gia đồng hành, giảng dạy và hỗ trợ học sinh khiếm thính tại **Trường PTCS Dân lập Dạy trẻ Câm Điếc Hà Nội** (phường Thanh Xuân, Hà Nội).

---

## 🛠 KỸ NĂNG KỸ THUẬT (TECHNICAL SKILLS)

- **Ngôn ngữ lập trình:** Python, C++, C, SQL, Bash Shell
- **Xử lý ảnh & Thị giác máy tính:** OpenCV, PyTorch, YOLOv5/v8, ONNX Runtime, TensorRT, Qdrant Vector DB
- **Hệ thống, Backend & Triển khai:** FastAPI, Docker & Docker Compose, Redis, Linux (Ubuntu), Git, GitHub Actions
