---
title: "Tạo Vector Search Index"
date: 2026-07-02
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Bây giờ dữ liệu mẫu đã sẵn sàng, hãy tạo Vector Search index trên trường `plot_embedding`.

## Mở trang Search & Vector Search

1. Trong thanh điều hướng bên trái, nhấn **Search & Vector Search**.

![Trang Search & Vector Search](/images/search-vector-search-landing.webp)

2. Nhấn **Create Search Index**.

## Chọn loại index

1. Chọn **Vector Search** làm loại tìm kiếm.
2. Chọn **Bring your own embeddings** vì collection `embedded_movies` đã chứa sẵn vector `plot_embedding`.

![Chọn loại Vector Search index](_assest/create-vector-search-index-type.webp)

## Đặt tên index và chọn nguồn dữ liệu

1. Nhập tên index, ví dụ `vector_index`.
2. Chọn cơ sở dữ liệu `sample_mflix` và collection `embedded_movies`.
3. Chọn **JSON Editor** làm phương thức cấu hình.

![Tên index và nguồn dữ liệu](_assest/vector-index-name-source.webp)

## Nhập định nghĩa index

Dán JSON sau vào trình soạn thảo:

{{< jsonfile path="data/vector-index.json" >}}

![JSON editor với định nghĩa vector index](_assest/vector-index-json-editor.webp)

{{% notice info %}}
Nếu trường `plot_embedding` của bạn có số chiều khác, hãy thay đổi `numDimensions` cho phù hợp. Giá trị này phải giống nhau cho mọi tài liệu trong collection.
{{% /notice %}}

## Xem lại và tạo

1. Nhấn **Next** để xem lại định nghĩa.

![Xem lại vector search index](_assest/vector-index-review.webp)

2. Nhấn **Create Vector Search Index**.

Atlas xây dựng chỉ mục. Thời gian lập chỉ mục ban đầu phụ thuộc vào kích thước collection; với `embedded_movies` thường hoàn thành trong một hoặc hai phút.

## Xác minh index

Khi trạng thái index là **Ready** và **Queryable**, bạn có thể chạy các truy vấn vector search.

![Danh sách vector search index hiển thị trạng thái Ready](_assest/vector-index-list-ready.webp)

Bạn cũng có thể mở **Status Details** để xác nhận 100% tài liệu đã được lập chỉ mục.

![Chi tiết trạng thái vector search index](_assest/vector-index-status-details.webp)
