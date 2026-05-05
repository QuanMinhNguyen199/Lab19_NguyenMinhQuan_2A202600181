#  Lab Day 19: Hệ Thống GraphRAG với Tech Company Corpus

Dự án này triển khai một hệ thống **GraphRAG** (Graph Retrieval-Augmented Generation) hoàn chỉnh, cho phép truy vấn tri thức đa bước (multi-hop) từ bộ dữ liệu các công ty công nghệ AI. Hệ thống sử dụng đồ thị tri thức để vượt qua giới hạn của RAG truyền thống (Flat RAG).

---

##  Mục tiêu bài Lab
*   Hiểu rõ quy trình **Entity Extraction** (Trích xuất thực thể) và **Relation Extraction** (Trích xuất quan hệ).
*   Xây dựng hoàn chỉnh một pipeline GraphRAG: từ lập chỉ mục (**Indexing**) đến truy vấn đa bước (**Multi-hop Querying**).
*   Đánh giá sự khác biệt về độ chính xác giữa Flat RAG và GraphRAG.

---

##  Công nghệ sử dụng
*   **Cơ sở dữ liệu đồ thị**: Neo4j (Chạy qua Docker).
*   **Mô hình ngôn ngữ (LLM)**: Qwen2.5:7b chạy Local qua Ollama.
*   **Ngôn ngữ lập trình**: Python (Thư viện: `neo4j`, `pandas`, `ollama`, `networkx`).
*   **Môi trường**: Jupyter Notebook (`.ipynb`) trên Windows.

---

##  Hướng dẫn cài đặt và vận hành

### 1. Khởi chạy Neo4j bằng Docker
Mở PowerShell và chạy lệnh sau để khởi động Database:
docker run --name neo4j-lab19 -p 7474:7474 -p 7687:7687 -d -e NEO4J_AUTH=neo4j/matkhau123 neo4j:latest

### 2. Thiết lập mô hình Ollama
Tải và chạy mô hình Qwen2.5 (phiên bản 7B):

PowerShell
ollama run qwen2.5:7b

### 3. Cài đặt thư viện Python
PowerShell
pip install neo4j pandas ollama matplotlib networkx
---

### Quy trình thực hiện (Pipeline)
> Indexing: LLM đọc dữ liệu "Tech Company Corpus" và chuyển đổi thành các bộ ba (Subject, Predicate, Object).
> Construction: Đẩy dữ liệu vào Neo4j để xây dựng đồ thị tri thức.
Querying:
Nhận câu hỏi từ người dùng.
Trích xuất thực thể chính.
Duyệt đồ thị (Traverse) các node lân cận trong phạm vi 2-hop.
Gộp thông tin tìm được gửi cho LLM để tạo câu trả lời cuối cùng.
--- 

### Kết quả Benchmark
Dự án bao gồm bảng so sánh 20 câu hỏi benchmark giữa Flat RAG và GraphRAG.

Flat RAG: Thường gặp hiện tượng "ảo giác" (hallucination) hoặc thiếu thông tin liên kết ở các câu hỏi đa bước.

GraphRAG: Trả lời chính xác nhờ khả năng kết nối tri thức qua các quan hệ thực tế trong đồ thị.

### Phân tích chi phí & Hiệu năng
Chi phí (Token usage): 0 VNĐ nhờ sử dụng Ollama chạy Local.

Thời gian (Latency):

Truy xuất đồ thị: < 50ms (Neo4j tối ưu hóa truy vấn liên kết).

Sinh câu trả lời: 2-5 giây (Tùy thuộc cấu hình phần cứng chạy LLM).

***Sinh viên thực hiện***: Nguyễn Minh Quân
***Mã sinh viên***: 2A202600181