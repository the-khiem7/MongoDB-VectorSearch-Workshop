---
title: "Truy vấn Vector Search"
date: 2026-07-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

Stage `$vectorSearch` thực hiện tìm kiếm ngữ nghĩa bằng cách so sánh vector truy vấn với các vector đã lập chỉ mục. Bạn có thể chạy nó từ giao diện Atlas, `mongosh` hoặc bất kỳ driver MongoDB nào.

## Vector truy vấn

Vector truy vấn là embedding của văn bản bạn muốn tìm. Ví dụ, câu "các bộ phim về khám phá không gian" được chuyển thành vector 1536 chiều bởi cùng mô hình embedding đã dùng cho các tài liệu.

Trong workshop này, hãy thay placeholder bên dưới bằng một vector truy vấn 1536 chiều thực tế. Trong ứng dụng thực tế, bạn sẽ tạo vector động bằng cách gọi embedding API.

## Pipeline cơ bản

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* dán vector truy vấn 1536 chiều vào đây */ ],
      "numCandidates": 100,
      "limit": 10
    }
  },
  {
    "$project": {
      "title": 1,
      "plot": 1,
      "score": { "$meta": "vectorSearchScore" }
    }
  }
]
```

### Các tham số chính

| Tham số | Mục đích |
|---------|----------|
| `index` | Tên của Vector Search index. |
| `path` | Trường tài liệu chứa vector. |
| `queryVector` | Vector biểu diễn truy vấn. |
| `numCandidates` | Số tài liệu xem xét trong quá trình tìm kiếm xấp xỉ. Giá trị cao hơn cải thiện độ thu hồi nhưng làm chậm tốc độ. |
| `limit` | Số tài liệu tối đa trả về. |

## Chạy truy vấn trong Atlas

1. Mở collection `sample_mflix.embedded_movies`.
2. Chuyển sang tab **Aggregations**.
3. Chuyển sang chế độ **Text** (hoặc thêm từng stage `$vectorSearch` và `$project` một cách riêng lẻ).
4. Dán toàn bộ JSON pipeline.

![Ví dụ aggregation pipeline](_assest/aggregation-pipeline-example.webp)

5. Nhấn **Run**.

Kết quả hiển thị các bộ phim có nội dung gần nghĩa nhất với truy vấn, được sắp xếp theo điểm liên quan.

## Chạy truy vấn trong mongosh

Kết nối bằng `mongosh` với connection string từ Atlas, sau đó chạy:

```javascript
use("sample_mflix");

db.embedded_movies.aggregate([
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* dán vector truy vấn vào đây */ ],
      "numCandidates": 100,
      "limit": 10
    }
  },
  {
    "$project": {
      "title": 1,
      "plot": 1,
      "score": { "$meta": "vectorSearchScore" }
    }
  }
]);
```

## Thử các truy vấn khác

Thay vector truy vấn bằng embedding của các khái niệm khác, ví dụ:

- "phim hài lãng mạn ở New York"
- "phim về vụ cướp với cái kết bất ngờ"
- "phim hoạt hình về tình bạn"

Các tài liệu trả về sẽ khớp ý nghĩa của truy vấn ngay cả khi không chứa đúng các từ đó.
