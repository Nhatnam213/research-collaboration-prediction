<h1 align="center">🔮 Future Research Collaboration Prediction  
<br>(Dự đoán hợp tác nghiên cứu tương lai và gợi ý đối tác khoa học)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python&style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/NetworkX-Link Prediction-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Node2Vec-Embedding-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Field-Data Science-orange?style=for-the-badge" />
</p>

---

# 🧩 1. Introduction (Giới thiệu)

Identifying and predicting future collaborations in scientific networks plays a crucial role in  
boosting innovation and optimizing academic resource allocation.  
*(Việc xác định và dự đoán hợp tác trong mạng nghiên cứu đóng vai trò quan trọng trong đổi mới sáng tạo.)*

This project builds a **future collaboration prediction model** using:

- Classical link prediction heuristics  
- Node2Vec graph embedding  
- Co-author network structures  
- Evaluation via AUC-ROC & AUC-PR  

---

# 🗂 2. Dataset (Dữ liệu)

Dataset inherited from **Project 1A**:

- >9,000 authors  
- >136,000 co-author edges  
- Graph filtered to 3,217 nodes and 92,660 weighted edges  

Each row:

| Column | Description |
|--------|-------------|
| Author1 | First author |
| Author2 | Second author |
| Weight | Number of co-authored papers |

---

Graph scale after filtering:

| Metric | Value |
|-------|--------|
| Nodes | 3,217 |
| Edges | 92,660 |
| Components | 4 |
| Density | 0.018 |

---

# 🔍 4. Link Prediction Methods (Các phương pháp dự đoán liên kết)

## **A. Local Structural Heuristics (Thuật toán cục bộ)**  
Used 5 classical similarity measures:

| Method | Formula | Meaning |
|--------|---------|---------|
| **CN** | |N(u) ∩ N(v)| | Common neighbors |
| **Jaccard** | |∩| / |∪| | Structural overlap |
| **Adamic–Adar** | Σ 1/log(deg(w)) | Rare neighbors matter more |
| **Preferential Attachment** | deg(u) × deg(v) | Highly-connected nodes link more |
| **Resource Allocation** | Σ 1/deg(w) | Resource distribution principle |

---

## **B. Node2Vec Embedding (Học biểu diễn Node2Vec)**  

- Maps each author → vector  
- Uses biased random walks  
- Similarity measured by **cosine similarity**  

Node2Vec captures *global* structure.

---

# 📊 5. Model Evaluation (Đánh giá mô hình)

### Metrics:

- **AUC-ROC**  
- **AUC-PR**  
- Precision@K  
- Recall@K  

---

# 🏆 6. Results (Kết quả đánh giá)

## **⭐ Bảng so sánh thuật toán (Algorithm Comparison Table)**

| Method | AUC-ROC | AUC-PR | Nhận xét |
|--------|---------|--------|----------|
| **Jaccard** | **0.9977** | **0.9961** | Xuất sắc, phân tách tốt |
| **Adamic–Adar** | 0.9975 | 0.9955 | Cân bằng tốt |
| **Resource Allocation** | 0.9975 | 0.9953 | Hiệu quả cao |
| **Common Neighbors** | 0.9973 | 0.9954 | Đơn giản nhưng mạnh |
| **Preferential Attachment** | 0.7963 | 0.7814 | Yếu, thiên lệch độ bậc |
| **Node2Vec** | 0.5000 | 0.5002 | Kém — chưa tối ưu tham số |

---

# 📈 7. Visualization (Trực quan hóa)

- ROC curves  
- PR curves  
- Histogram & Boxplot similarity distributions  
- Top-10 predicted edges for each method  
- Compare original vs. train graph  

All images included in `/images/` or notebook.

---

# 🧠 8. Discussion (Thảo luận)

### Key findings:

- Heuristic methods outperform embedding methods  
- Strong community structure → local similarity works extremely well  
- Node2Vec underperforms due to:
  - fragmented graph  
  - insufficient random walk length  
  - unoptimized parameters (p, q, walk_length)

### Limitations:

- Only structure-based features used  
- No semantic information (titles/keywords)  
- Node2Vec needs hyperparameter tuning  

### Future directions:

- Combine structural + textual embeddings  
- Apply GraphSAGE, GAT, GNNs  
- Temporal link prediction over years  

---

# 🎓 9. Team Members (Thành viên thực hiện)

**Contributors:**
- Hà Thế Anh  
- Nguyễn Nhật Nam  
- Hoàng Quang Minh  

**Supervisor:**  
- Lê Nhật Tùng – HUTECH University  

---

# 📚 10. References (Tài liệu tham khảo)

Full reference list is included in the PDF.  
*(Toàn bộ tài liệu tham khảo đã được trích dẫn trong báo cáo PDF kèm theo.)*

# 🕸 3. Research Workflow (Quy trình nghiên cứu)

