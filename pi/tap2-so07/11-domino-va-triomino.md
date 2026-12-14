---
layout: pi_article
issue_slug: "tap2-so07"
volume: 2
issue: 7
year: 2018
slug: "11-domino-va-triomino"
section: "Toán của Bi"
title: "Domino và Triomino"
author: "Đào Thị Thu Hà"
pages: "57–59"
lang: vi
permalink: /pi/tap2-so07/11-domino-va-triomino/
---

Bài viết dẫn dắt học sinh khám phá toán học tổ hợp đếm số quân cờ thông qua hai trò chơi quen thuộc: **Domino** và **Triomino**.

![Minh họa quân Domino và Triomino](/public/pi/tap2-so07/figures/domino-triomino-tiles.svg)

## 1. Vì sao một bộ Domino chuẩn có đúng 28 quân?

Mỗi quân Domino có hai đầu, mỗi đầu mang số chấm từ 0 đến 6:

- **Quân bò** (hai đầu có số chấm bằng nhau: 0–0, 1–1, ..., 6–6): có đúng **7** quân.
- **Quân không phải quân bò** (hai đầu có số chấm khác nhau): Có $$7 \times 6 = 42$$ cách chọn có thứ tự cho đầu thứ nhất và đầu thứ hai. Nhưng mỗi quân Domino thực tế (ví dụ 4–6 và 6–4 khi xoay ngược lại) chỉ là **một** quân duy nhất, nên số quân khác nhau là:
  $$42 : 2 = 21\text{ (quân)}.$$

Vậy tổng cộng một bộ Domino đầy đủ có:

$$7 + 21 = 28\text{ (quân)}.$$

## 2. Mở rộng sang Triomino

Quân **Triomino** có dạng tam giác đều, mỗi đỉnh ghi một chữ số từ 0 đến 5 (theo chiều kim đồng hồ quanh tam giác). Khác với Domino (chỉ có 2 đầu nên chỉ có một cách hoán đổi), mỗi tam giác đều có **3** phép xoay tương đương, nên khi đếm số quân Triomino có ba số khác nhau (hoặc hai số giống nhau, ba số giống nhau), học sinh cần chia cho số phép xoay trùng nhau để tìm tổng số quân của bộ Triomino (56 quân khi dùng các số từ 0 đến 5).
