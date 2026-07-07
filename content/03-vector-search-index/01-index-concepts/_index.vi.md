---
title: "Khái niệm về index"
date: 2026-07-02
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Vector Search trong MongoDB Atlas yêu cầu một loại chỉ mục đặc biệt gọi là **Vector Search index**. Nó khác với chỉ mục MongoDB thông thường và chỉ mục Atlas Search toàn văn.

## Tại sao cần chỉ mục chuyên dụng?

Chỉ mục MongoDB thông thường được tối ưu cho các truy vấn bằng, phạm vi và sắp xếp trên giá trị vô hướng. Vector Search index được tối ưu cho **tìm kiếm tương tự** trong không gian nhiều chiều. Nếu không có nó, Atlas sẽ phải so sánh vector truy vấn với từng tài liệu, điều này quá chậm với các collection lớn.

## Các trường của Vector Search Index

Định nghĩa trường vector có bốn thuộc tính chính:

| Thuộc tính | Mô tả |
|------------|-------|
| `type` | Phải là `"vector"`. |
| `path` | Trường tài liệu chứa vector, ví dụ `"plot_embedding"`. |
| `numDimensions` | Số phần tử trong mỗi vector, ví dụ `1536`. |
| `similarity` | Hàm khoảng cách: `"euclidean"`, `"cosine"` hoặc `"dotProduct"`. |

### Các hàm tương tự

- **cosine** — đo cosin của góc giữa hai vector. Dùng khi chỉ hướng của vector quan trọng, không phải độ lớn. Đây là lựa chọn phổ biến nhất cho embedding văn bản.
- **euclidean** — đo khoảng cách đường thẳng. Dùng khi vị trí tuyệt đối quan trọng.
- **dotProduct** — đo tích vô hướng. Dùng khi vector đã được chuẩn hóa và bạn muốn một phương án thay thế nhanh cho cosine.

## Nén Vector

Các vector nhiều chiều tiêu tốn đáng kể dung lượng lưu trữ và bộ nhớ. MongoDB Atlas sử dụng **scalar quantization** để nén vector theo mặc định, giảm dung lượng lưu trữ trong khi vẫn duy trì độ chính xác tìm kiếm.

### Scalar Quantization hoạt động như thế nào

Scalar quantization ánh xạ mỗi giá trị số thực trong vector sang một khoảng số nhỏ hơn (thường từ float 32-bit sang integer 8-bit hoặc 4-bit). Điều này giảm kích thước vector khoảng **4 lần** trong khi vẫn giữ được 95–98% độ chính xác tìm kiếm ban đầu.

### Đánh đổi giữa nén và độ chính xác

| Mức nén | Lưu trữ tiết kiệm | Độ chính xác |
|---------|-------------------|--------------|
| Tối thiểu | Thấp | Gần như tuyệt đối |
| ~4× (mặc định) | Cao | 95–98% |
| Tối đa | Rất cao | Suy giảm |

Lượng tử hóa mặc định của MongoDB cân bằng thực tế: tiết kiệm lưu trữ đáng kể với ảnh hưởng tối thiểu đến chất lượng kết quả.

### Cấu hình

Khi định nghĩa Vector Search Index, bạn có thể tùy chọn chỉ định kiểu nén trong định nghĩa index. Nếu bỏ qua, Atlas tự động áp dụng scalar quantization.

{{% notice info %}}
Scalar quantization mặc định trong MongoDB Atlas được áp dụng tự động. Bạn chỉ cần ghi đè khi có yêu cầu đặc biệt về độ chính xác hoặc hiệu năng.
{{% /notice %}}

## Atlas Search và Vector Search

| Tính năng | Atlas Search | Vector Search |
|-----------|-------------|---------------|
| Use case | Tìm kiếm toàn văn, faceting | Tìm kiếm tương đồng ngữ nghĩa |
| Query stage | `$search` | `$vectorSearch` |
| Loại chỉ mục | Lucene search index | Vector search index |
| Đầu vào | Truy vấn văn bản, bộ lọc | Truy vấn vector, bộ lọc |

Cả hai có thể tồn tại trên cùng một cluster, vì vậy bạn có thể kết hợp tìm kiếm toàn văn và tìm kiếm ngữ nghĩa trong cùng một ứng dụng.

![Khả năng Vector Search trong Atlas](/images/vector-search-capability.png)

## Ví dụ định nghĩa index

{{< jsonfile path="data/vector-index.json" >}}

Trang tiếp theo bạn sẽ tạo chỉ mục này qua giao diện Atlas.
