---
title: "Dọn dẹp và bước tiếp theo"
date: 2026-07-02
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Khi đã thử nghiệm xong, hãy dọn dẹp tài nguyên Atlas để tránh phí phát sinh ngoài ý muốn.

## Các tùy chọn dọn dẹp

### Tùy chọn 1: Xóa cluster

Xóa cluster sẽ loại bỏ toàn bộ dữ liệu, chỉ mục và chi phí liên quan.

1. Vào trang **Clusters**.
2. Nhấn menu **...** bên cạnh cluster.
3. Chọn **Terminate**.
4. Xác nhận việc hủy.

### Tùy chọn 2: Xóa mục IP allow-all

Nếu bạn muốn giữ cluster nhưng đóng quyền truy cập công khai:

1. Vào **Database & Network Access**.
2. Mở tab **IP Access List**.
3. Tìm mục `0.0.0.0/0` và nhấn **Delete**.

## Học tiếp

- **Tài liệu MongoDB Atlas Vector Search**: [https://www.mongodb.com/docs/atlas/atlas-vector-search/](https://www.mongodb.com/docs/atlas/atlas-vector-search/)
- **Xây dựng ứng dụng RAG** với Atlas Vector Search và framework LLM yêu thích.
- **Khám phá Atlas Search** để kết hợp tìm kiếm toàn văn và vector search.
- **Thử các MongoDB driver** để tích hợp `$vectorSearch` vào ứng dụng Node.js, Python, Java, Go hoặc .NET.

## Tóm tắt workshop

Bạn đã học cách:

- Giải thích vector search và embedding.
- Tạo cluster MongoDB Atlas miễn phí.
- Tải và kiểm tra dữ liệu vector mẫu.
- Tạo Vector Search index.
- Chạy truy vấn `$vectorSearch` với bộ lọc và tính điểm.
- Xây dựng pipeline gợi ý với logic nghiệp vụ và tính điểm tùy chỉnh.
- Hiểu chiến lược gợi ý kết hợp (hybrid).
- Dọn dẹp tài nguyên Atlas một cách có trách nhiệm.

Hãy tiếp tục thử nghiệm với dữ liệu và mô hình embedding của riêng bạn để đưa tìm kiếm ngữ nghĩa vào ứng dụng.
