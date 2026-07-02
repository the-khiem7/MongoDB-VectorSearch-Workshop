---
title: "Tải dữ liệu mẫu"
date: 2026-07-02
weight: 4
chapter: false
pre: " <b> 2.4. </b> "
---

Nếu bạn đã chọn **Preload sample dataset** khi tạo cluster, Atlas đã tải sẵn một số cơ sở dữ liệu mẫu. Collection bạn cần là `sample_mflix.embedded_movies`.

## Kiểm tra dữ liệu mẫu

1. Chờ đến khi cluster ở trạng thái **Active**.
2. Trên trang **Clusters**, nhấn **Browse Collections**.
3. Tìm cơ sở dữ liệu `sample_mflix` và collection `embedded_movies`.

![Trang cluster với banner tải dữ liệu mẫu](_assest/cluster-load-sample-data.webp)

4. Mở `embedded_movies` và kiểm tra một tài liệu. Bạn sẽ thấy các trường như `title`, `plot`, `genres` và quan trọng nhất là `plot_embedding` — một mảng gồm 1536 số.

## Nếu dữ liệu mẫu bị thiếu

Nếu bạn không preload dữ liệu, hãy tải thủ công:

1. Trên trang **Clusters**, nhấn menu **...** bên cạnh cluster.
2. Chọn **Load Sample Dataset**.
3. Chờ quá trình import hoàn tất. Có thể mất vài phút.

## Dạng tài liệu mẫu

Một tài liệu `embedded_movies` điển hình trông như sau:

```json
{
  "_id": { "$oid": "..." },
  "title": "The Matrix",
  "plot": "A computer hacker learns about the true nature of his reality...",
  "genres": ["Action", "Sci-Fi"],
  "plot_embedding": [
    0.0123, -0.0456, 0.0789, "... tổng cộng 1536 chiều"
  ]
}
```

Trường `plot_embedding` là mục tiêu mà Vector Search Index sẽ tạo trong phần tiếp theo.

{{% notice tip %}}
Bạn cũng có thể dùng dữ liệu của riêng mình. Chỉ cần đảm bảo mỗi tài liệu có trường vector với số chiều nhất quán.
{{% /notice %}}
