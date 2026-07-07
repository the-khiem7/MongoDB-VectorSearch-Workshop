---
title: "Xây dựng Pipeline Gợi ý"
date: 2026-07-06
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Stage `$vectorSearch` trả về các tài liệu có nội dung tương đồng với vector truy vấn. Tuy nhiên, trong một hệ thống gợi ý thực tế, bạn hầu như luôn cần nhiều hơn sự tương đồng đơn thuần — bạn cần các quy tắc nghiệp vụ, bộ lọc metadata và logic xếp hạng tùy chỉnh. Aggregation pipeline chính là công cụ phù hợp.

## Aggregation là nền tảng

Mỗi lần gọi `$vectorSearch` đã là một stage trong aggregation pipeline. Điều này có nghĩa là bạn có thể kết nối nó với bất kỳ stage nào MongoDB cung cấp: `$match`, `$sort`, `$group`, `$lookup`, `$addFields`, v.v. Mô hình pipeline cho phép bạn biến một tìm kiếm tương đồng đơn giản thành một công cụ gợi ý hoàn chỉnh mà không cần rời khỏi cơ sở dữ liệu.

## Từ tìm kiếm tương đồng đến gợi ý

Tìm kiếm vector cơ bản trả lời "những mục nào tương tự nhất với đầu vào này?" Hệ thống gợi ý trả lời "tôi nên hiển thị mục nào cho người dùng này ngay bây giờ?" Sự khác biệt nằm ở các ràng buộc bổ sung:

- Lọc theo metadata (thể loại, khoảng giá, năm phát hành)
- Tăng điểm cho một số danh mục hoặc thương hiệu nhất định
- Loại trừ các mục người dùng đã xem hoặc đã mua
- Áp dụng trọng số cá nhân hóa dựa trên lịch sử người dùng

Tất cả các ràng buộc này đều có thể biểu diễn dưới dạng các stage aggregation theo sau `$vectorSearch`.

## Thiết kế Pipeline Đa Stage

### Stage 1: Truy xuất ứng viên (`$vectorSearch`)

Bắt đầu với `numCandidates` và `limit` rộng để có tập ứng viên lớn.

```javascript
{
  "$vectorSearch": {
    "index": "vector_index",
    "path": "plot_embedding",
    "queryVector": [ /* vector truy vấn */ ],
    "numCandidates": 200,
    "limit": 50
  }
}
```

### Stage 2: Lọc nghiệp vụ (`$match`)

Loại bỏ các kết quả không đáp ứng tiêu chí nghiệp vụ.

```javascript
{
  "$match": {
    "genres": { "$in": ["Action", "Sci-Fi"] },
    "year": { "$gte": 2000 },
    "imdb.rating": { "$gte": 6.0 }
  }
}
```

### Stage 3: Làm giàu điểm số (`$addFields`)

Kết hợp `vectorSearchScore` với các tín hiệu khác như độ phổ biến, độ mới hoặc mức độ ưa thích của người dùng.

```javascript
{
  "$addFields": {
    "combinedScore": {
      "$add": [
        { "$meta": "vectorSearchScore" },
        { "$multiply": [ { "$ifNull": [ "$imdb.rating", 0 ] }, 0.1 ] }
      ]
    }
  }
}
```

### Stage 4: Xếp hạng cuối cùng (`$sort` + `$limit`)

Sắp xếp theo điểm kết hợp và trả về kết quả hàng đầu.

```javascript
{
  "$sort": { "combinedScore": -1 }
},
{
  "$limit": 10
}
```

## Ví dụ đầy đủ

Pipeline sau truy xuất các phim hành động hoặc khoa học viễn tưởng từ năm 2000 trở đi với điểm IMDb tối thiểu 6.0, xếp hạng theo tổ hợp điểm tương đồng ngữ nghĩa và điểm IMDb, sau đó trả về top 10:

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* vector truy vấn */ ],
      "numCandidates": 200,
      "limit": 50
    }
  },
  {
    "$match": {
      "genres": { "$in": ["Action", "Sci-Fi"] },
      "year": { "$gte": 2000 },
      "imdb.rating": { "$gte": 6.0 }
    }
  },
  {
    "$addFields": {
      "combinedScore": {
        "$add": [
          { "$meta": "vectorSearchScore" },
          { "$multiply": [ { "$ifNull": [ "$imdb.rating", 0 ] }, 0.1 ] }
        ]
      }
    }
  },
  {
    "$sort": { "combinedScore": -1 }
  },
  {
    "$limit": 10
  },
  {
    "$project": {
      "title": 1,
      "year": 1,
      "genres": 1,
      "plot": 1,
      "vectorScore": { "$meta": "vectorSearchScore" },
      "combinedScore": 1
    }
  }
]
```

{{% notice tip %}}
Điều chỉnh hệ số nhân cho `imdb.rating` tùy theo mức độ bạn muốn độ phổ biến ảnh hưởng đến thứ hạng cuối cùng. Hệ số cao hơn ưu tiên các phim phổ biến; hệ số thấp hơn giữ thứ hạng gần với độ tương đồng ngữ nghĩa thuần túy.
{{% /notice %}}

## Điểm cần nhớ

- Stage `$vectorSearch` tích hợp liền mạch với toàn bộ aggregation framework.
- Bộ lọc metadata, quy tắc nghiệp vụ và tính điểm tùy chỉnh được thêm vào dưới dạng các stage tiếp theo.
- Pipeline đa stage cho phép bạn xây dựng logic gợi ý cấp production mà không cần cơ sở hạ tầng bổ sung.
