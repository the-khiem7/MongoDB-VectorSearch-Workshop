---
title: "Gợi ý Kết hợp: Vector Search + Collaborative Filtering"
date: 2026-07-06
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Vector search là phương pháp **dựa trên nội dung (content-based)**: nó gợi ý các mục tương tự với truy vấn dựa trên đặc tính nội tại của chúng (cốt truyện, mô tả, tính năng). Một họ gợi ý lớn khác là **collaborative filtering**, dựa trên hành vi của nhiều người dùng để đưa ra các mục mà những người dùng tương tự đã thích. Kết hợp cả hai — **gợi ý kết hợp (hybrid)** — mang lại phạm vi bao phủ rộng hơn và độ chính xác cao hơn so với từng phương pháp riêng lẻ.

## Hai họ gợi ý

| Phương pháp | Tín hiệu | Điểm mạnh | Điểm yếu |
|-------------|----------|-----------|----------|
| Content-Based (Vector Search) | Đặc tính mục (cốt truyện, mô tả, danh mục) | Hoạt động cho mục mới; không cần lịch sử người dùng | Có thể quá chuyên biệt; thiếu bất ngờ |
| Collaborative Filtering | Tương tác người dùng-mục (đánh giá, mua hàng, nhấp chuột) | Khám phá kết nối bất ngờ; thích ứng xu hướng | Vấn đề cold-start cho mục mới hoặc người dùng mới |

## Tại sao kết hợp?

Hệ thống kết hợp thừa hưởng điểm mạnh của cả hai phương pháp đồng thời giảm thiểu điểm yếu riêng:

- **Giảm cold-start** — Mục mới chưa có lịch sử tương tác vẫn được gợi ý qua vector embedding (content-based). Người dùng mới nhận gợi ý dựa trên độ tương đồng mục cho đến khi hồ sơ hành vi được xây dựng.
- **Khám phá bất ngờ** — Collaborative filtering có thể đưa ra các mục không tương đồng về cấu trúc với truy vấn nhưng được người dùng có sở thích tương tự yêu thích.
- **Bao phủ** — Content-based bao phủ "đuôi dài" của các mục ngách; collaborative filtering bao phủ các mục phổ biến và thịnh hành.

## Kiến trúc trên MongoDB

Vector search index trên `embedded_movies` xử lý nhánh content-based. Collaborative filtering có thể được triển khai trong cùng pipeline aggregation bằng cách kết nối collection tương tác người dùng qua `$lookup` và `$group`, sau đó kết hợp điểm số.

{{<mermaid align="center">}}
graph TD
    subgraph Aggregation_Pipeline["Aggregation Pipeline"]
        A["$vectorSearch<br/>(Content-Based / Vector Search)"]
        B["$addFields<br/>(gộp điểm)"]
        C["$sort + $limit"]
        A --> B --> C
    end
{{< /mermaid >}}

## Khi nào dùng phương pháp nào

- Dùng **vector search thuần túy** khi bạn có đặc tính mục phong phú nhưng ít hoặc không có dữ liệu tương tác người dùng.
- Dùng **collaborative filtering** khi bạn có dữ liệu hành vi người dùng dồi dào nhưng đặc tính mục thưa thớt hoặc không đáng tin cậy.
- Dùng **kết hợp (hybrid)** khi bạn có cả hai và muốn tận dụng ưu điểm của cả hai — đây là mẫu hầu hết hệ thống gợi ý sản xuất đang theo.

{{% notice info %}}
Xây dựng pipeline collaborative filtering hoặc hybrid hoàn chỉnh cần dữ liệu tương tác người dùng, mà bộ dữ liệu `sample_mflix` không bao gồm. Các khái niệm ở đây đóng vai trò là bản thiết kế cho khi bạn áp dụng vector search trong ứng dụng thực tế có theo dõi hành vi người dùng.
{{% /notice %}}

## Điểm cần nhớ

- Vector search (content-based) và collaborative filtering bổ sung cho nhau, không cạnh tranh.
- Phương pháp kết hợp xử lý kịch bản cold-start tốt hơn từng phương pháp riêng lẻ.
- Aggregation framework của MongoDB có thể biểu diễn cả hai nhánh trong một pipeline duy nhất.
- Hầu hết hệ thống gợi ý sản xuất sử dụng một dạng kiến trúc kết hợp nào đó.
