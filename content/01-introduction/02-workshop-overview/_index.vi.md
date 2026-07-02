---
title: "Tổng quan workshop"
date: 2026-07-02
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

Trong workshop này bạn sẽ xây dựng một pipeline tìm kiếm ngữ nghĩa hoàn chỉnh trên MongoDB Atlas. Khi kết thúc, bạn sẽ có một cluster đang chạy, một vector search index và các truy vấn `$vectorSearch` hoạt động được.

## Bạn sẽ xây dựng gì

Kiến trúc tuân theo một mẫu phổ biến cho các ứng dụng AI hiện đại:

1. **Dữ liệu** — các tài liệu phim được lưu trong MongoDB Atlas.
2. **Embedding** — các vector biểu diễn sẵn cho nội dung từng bộ phim.
3. **Vector Search Index** — chỉ mục Atlas trên trường embedding.
4. **Truy vấn** — aggregation `$vectorSearch` nhận truy vấn ngôn ngữ tự nhiên, tìm các vector gần nhất và trả về các bộ phim liên quan nhất.

![Trang Search & Vector Search trong Atlas](/images/search-vector-search-landing.webp)

## Mục tiêu học tập

Sau khi hoàn thành workshop bạn có thể:

- Giải thích vai trò của embedding và vector index trong tìm kiếm ngữ nghĩa.
- Tạo và cấu hình cluster MongoDB Atlas miễn phí.
- Tải dữ liệu mẫu chứa vector embedding.
- Định nghĩa Vector Search Index với các thiết lập `path`, `numDimensions` và `similarity` đúng.
- Chạy pipeline tổng hợp `$vectorSearch` từ giao diện Atlas và từ `mongosh`.
- Thêm bộ lọc và projection để tinh chỉnh kết quả tìm kiếm.
- Diễn giải điểm liên quan `vectorSearchScore`.
- Dọn dẹp tài nguyên Atlas một cách có trách nhiệm.

## Dữ liệu mẫu

Các bài thực hành sử dụng collection `sample_mflix.embedded_movies` từ bộ dữ liệu mẫu của Atlas. Mỗi tài liệu chứa trường `plot_embedding` với 1536 chiều, được tạo bởi mô hình embedding của OpenAI. Nếu bộ dữ liệu mẫu của bạn có số chiều embedding khác, hãy điều chỉnh định nghĩa index cho phù hợp.

{{% notice info %}}
Cluster M0 của Atlas miễn phí nhưng có giới hạn về lưu trữ và tính toán. Chúng phù hợp để học tập và làm proof-of-concept nhỏ.
{{% /notice %}}
