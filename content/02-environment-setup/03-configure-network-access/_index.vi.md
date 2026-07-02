---
title: "Cấu hình truy cập mạng"
date: 2026-07-02
weight: 3
chapter: false
pre: " <b> 2.3. </b> "
---

Atlas chỉ cho phép kết nối từ các địa chỉ IP được thêm vào IP Access List của project. Cách khuyến nghị cho workshop này là thêm IP hiện tại của bạn.

## Thêm IP hiện tại

1. Trong thanh điều hướng bên trái, nhấn **Database & Network Access**, sau đó mở tab **IP Access List**.

![Trang Network Access](_assest/network-access-page.webp)

2. Nhấn **Add IP Address**.
3. Nhấn **Add Current IP Address**.
4. Thêm ghi chú như `my current ip`.
5. Nhấn **Confirm**.

Sau vài giây, mục này xuất hiện trong danh sách với trạng thái **Active**.

## Phương án thay thế: Cho phép mọi IP

Nếu IP công khai của bạn thay đổi thường xuyên, hoặc nếu bạn chạy workshop từ nhiều mạng khác nhau, bạn có thể cho phép kết nối từ mọi địa chỉ IP.

{{% notice warning %}}
Cho phép `0.0.0.0/0` sẽ để lộ cluster với toàn bộ internet. Chỉ dùng tùy chọn này cho mục đích học tập và xóa mục này ngay khi kết thúc workshop. Tuyệt đối không dùng `0.0.0.0/0` trong production.
{{% /notice %}}

1. Trong tab **IP Access List**, nhấn **Add IP Address**.
2. Nhập `0.0.0.0/0` vào trường **Access List Entry**.
3. Thêm ghi chú như `allow all`.

![Thêm IP allow-all](_assest/add-ip-allow-all.webp)

4. Nhấn **Confirm**.

Mục này xuất hiện trong danh sách với trạng thái **Active**.

![IP Access List với mục allow-all](_assest/ip-access-list-allow-all.webp)

Hãy nhớ xóa mục `0.0.0.0/0` khi bạn hoàn thành workshop.
