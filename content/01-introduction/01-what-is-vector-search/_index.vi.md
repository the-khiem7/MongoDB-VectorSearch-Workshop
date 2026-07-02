---
title: "Vector Search là gì?"
date: 2026-07-02
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

Tìm kiếm truyền thống tìm các từ hoặc mẫu ký tự khớp chính xác. Ngược lại, vector search tìm kiếm *ý nghĩa*. Đây là kỹ thuật nền tảng của tìm kiếm ngữ nghĩa, công cụ gợi ý và các pipeline retrieval-augmented generation (RAG).

## Embedding

**Embedding** là một danh sách các số — một vector — biểu diễn ý nghĩa của một đoạn dữ liệu như câu văn, hình ảnh hoặc mô tả sản phẩm. Các đối tượng có ý nghĩa tương đồng sẽ có vector gần nhau trong không gian nhiều chiều.

Ví dụ, hai câu sau:

- "Một đội phi hành gia khám phá sao Hỏa."
- "Các nhà du hành vũ trụ đến thăm hành tinh đỏ."

sẽ có vector gần nhau hơn nhiều so với câu "Tôi mua một chiếc xe đạp mới."

## Cơ sở dữ liệu vector

**Cơ sở dữ liệu vector** lưu trữ các vector này cùng với tài liệu gốc và cung cấp các chỉ mục chuyên dụng để tìm kiếm hiệu quả. MongoDB Atlas Vector Search lưu vector ngay bên trong tài liệu MongoDB thông thường và cho phép bạn truy vấn bằng aggregation framework quen thuộc.

## Tìm kiếm láng giềng gần xấp xỉ

So sánh vector truy vấn với hàng triệu vector đã lưu từng cái một rất chậm. Atlas sử dụng thuật toán **Approximate Nearest Neighbor (ANN)** để tìm các vector gần nhất mà không cần quét toàn bộ collection. Đánh đổi là mất một ít độ chính xác tuyệt đối để đổi lấy tốc độ cao hơn nhiều.

## Atlas Vector Search

MongoDB Atlas Vector Search là khả năng tích hợp sẵn, bổ sung vector index và stage tổng hợp `$vectorSearch` cho MongoDB Atlas. Bạn không cần một cơ sở dữ liệu hay công cụ tìm kiếm riêng — vector tồn tại cùng với dữ liệu vận hành của bạn.

![Khả năng Vector Search trong MongoDB Atlas](/images/vector-search-capability.png)

## Điểm cần nhớ

- Vector search tìm kiếm sự tương đồng về *ý nghĩa*, không chỉ khớp văn bản.
- Embedding chuyển dữ liệu thành vector số.
- Chỉ mục ANN giúp tìm kiếm tương tự nhanh ở quy mô lớn.
- MongoDB Atlas Vector Search kết hợp tìm kiếm vận hành và vector search trên một nền tảng.
