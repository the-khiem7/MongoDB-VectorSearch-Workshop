---
title: "Lọc và tính điểm"
date: 2026-07-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

Vector search hiếm khi chạy đơn lẻ. Trong production, bạn thường kết hợp với bộ lọc metadata, projection và ngưỡng điểm để định hình tập kết quả.

## Lọc bằng `$match`

Sau stage `$vectorSearch`, dùng `$match` để giữ lại chỉ các tài liệu thỏa mãn điều kiện bổ sung. Điều này hữu ích cho tìm kiếm có facet, kiểm soát truy cập hoặc lọc thể loại.

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* ... */ ],
      "numCandidates": 100,
      "limit": 50
    }
  },
  {
    "$match": {
      "genres": "Sci-Fi"
    }
  },
  {
    "$project": {
      "title": 1,
      "plot": 1,
      "genres": 1,
      "score": { "$meta": "vectorSearchScore" }
    }
  }
]
```

{{% notice tip %}}
Đặt `$match` **sau** `$vectorSearch`, không phải trước. Atlas sẽ lọc các kết quả tìm kiếm xấp xỉ, đây là thứ tự thực thi đúng cho vector search.
{{% /notice %}}

## Pre-filter bên trong `$vectorSearch`

Bạn cũng có thể thêm `filter` bên trong stage `$vectorSearch`. Điều này giảm tập ứng viên trước khi so sánh vector và có thể cải thiện hiệu năng.

```javascript
{
  "$vectorSearch": {
    "index": "vector_index",
    "path": "plot_embedding",
    "queryVector": [ /* ... */ ],
    "numCandidates": 100,
    "limit": 10,
    "filter": {
      "genres": "Sci-Fi"
    }
  }
}
```

## Hiểu về điểm số

Trường `vectorSearchScore` trả về bởi `$meta` cho biết mức độ tương đồng của mỗi tài liệu so với vector truy vấn. Điểm cao hơn nghĩa là liên quan hơn.

- Điểm số không phải xác suất; chúng là thứ hạng tương đối.
- Kết quả đầu tiên thường có điểm cao nhất, nhưng giá trị tuyệt đối phụ thuộc vào hàm tương tự và dữ liệu.
- Chỉ nên dùng ngưỡng điểm sau khi quan sát phân phối trên tập dữ liệu của bạn.

## Projection và định dạng

Dùng `$project` để kiểm soát các trường trả về và đổi tên trường điểm:

```javascript
{
  "$project": {
    "_id": 0,
    "title": 1,
    "plot": 1,
    "relevance": { "$meta": "vectorSearchScore" }
  }
}
```

## Ví dụ đầy đủ

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* ... */ ],
      "numCandidates": 150,
      "limit": 20,
      "filter": { "year": { "$gte": 2000 } }
    }
  },
  {
    "$match": { "genres": "Sci-Fi" }
  },
  {
    "$project": {
      "title": 1,
      "year": 1,
      "plot": 1,
      "score": { "$meta": "vectorSearchScore" }
    }
  },
  {
    "$sort": { "score": -1 }
  }
]
```

Pipeline này tìm các bộ phim khoa học viễn tưởng được phát hành từ năm 2000 trở đi, có nội dung gần nghĩa nhất với truy vấn.
