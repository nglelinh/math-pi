---
layout: pi_article
issue_slug: "tap2-so07"
volume: 2
issue: 7
year: 2018
slug: "02-toan-hoc-trong-su-ra-doi-cua-may-chup-cat-lop"
section: "Toán học và Đời sống"
title: "Toán học trong sự ra đời của máy chụp cắt lớp"
author: "Nguyễn Hoàng Vũ"
pages: "8–11"
lang: vi
permalink: /pi/tap2-so07/02-toan-hoc-trong-su-ra-doi-cua-may-chup-cat-lop/
---

## 1. Mở đầu

Từ phát hiện tia X của Wilhelm Conrad Roentgen năm 1895, y học hiện đại đã phát triển kỹ thuật **chụp cắt lớp vi tính** (CT — *Computed Tomography*, từ tiếng Hy Lạp *tomos* nghĩa là lát cắt). Thay vì chỉ thu một ảnh X-quang phẳng, máy CT cho nguồn tia X quay quanh bệnh nhân và đo cường độ tia X thoát ra ở các góc chiếu khác nhau để tái tạo lại hình ảnh 3 chiều bên trong cơ thể.

![Sơ đồ chùm tia X qua lát cắt và đồ thị cường độ suy giảm](/public/pi/tap2-so07/figures/ct-radon-ray.svg)

## 2. Bài toán tomography và sự suy giảm tia X

Khi một tia X truyền thẳng sâu vào cơ thể theo quãng đường $$s$$ với cường độ $$I(s)$$, qua đoạn nhỏ $$\Delta s$$ cường độ giảm một lượng tỷ lệ với mật độ quang học $$u(s)$$ của mô:

$$\Delta I = -u(s) I(s) \Delta s \implies I'(s) = -u(s) I(s).$$

Lấy tích phân từ điểm vào (cường độ $$I_0$$) đến điểm ra (cường độ $$I_f$$), ta thu được định luật Beer–Lambert:

$$I_f = I_0 e^{-R}, \qquad R = \int u(s)\, ds.$$

Từ phép đo $$I_0$$ và $$I_f$$, máy tính biết được giá trị tích phân đường $$R = \ln(I_0 / I_f)$$ dọc theo tia X.

## 3. Biến đổi Radon và sự ra đời của máy CT

Bài toán cốt lõi của chụp cắt lớp là khôi phục hàm mật độ $$u(x, y)$$ trên toàn bộ lát cắt từ tập hợp các tích phân đường $$R$$ theo mọi phương và vị trí. Năm 1917, nhà toán học Áo **Johann Radon** (1887–1956) đã giải quyết trọn vẹn bài toán này bằng **biến đổi Radon** và công thức biến đổi ngược Radon. Nhiều thập kỷ sau, Allan Cormack và Godfrey Hounsfield đã ứng dụng kết quả toán học này để chế tạo máy chụp CT đầu tiên, mang lại cho hai ông giải Nobel Y sinh học năm 1979.
