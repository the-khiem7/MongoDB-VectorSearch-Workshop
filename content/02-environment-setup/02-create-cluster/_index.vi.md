---
title: "Tạo cluster"
date: 2026-07-02
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

Cluster là nhóm máy chủ lưu trữ các cơ sở dữ liệu của bạn. Trong workshop này bạn sẽ tạo cluster **M0** miễn phí.

## Triển khai cluster

1. Từ trang **Project Overview**, nhấn **Create a cluster**.
2. Trên trang triển khai, chọn **Free** (M0).

![Chọn mẫu cluster](_assest/deploy-cluster-templates.webp)

3. Chọn nhà cung cấp đám mây và region ưa thích. Chọn region gần bạn để độ trễ thấp hơn.
4. Nhập tên cluster, ví dụ `VectorSearchWorkshop`.
5. Đảm bảo tùy chọn **Preload sample dataset** được chọn. Tùy chọn này tải bộ dữ liệu `sample_mflix` tự động.

![Cấu hình tên và region cluster](_assest/deploy-cluster-configured.webp)

6. Nhấn **Create Deployment**.

Atlas cấp phát cluster. Quá trình này thường mất vài phút. Trong lúc chờ, Atlas hiển thị màn hình **Security Quickstart** để bạn tạo database user và cấu hình truy cập mạng.

{{% notice info %}}
Cluster M0 không yêu cầu phương thức thanh toán. Nếu Atlas yêu cầu thông tin thanh toán vì bạn chọn bậc trả phí, hãy quay lại và chọn bậc Free.
{{% /notice %}}
