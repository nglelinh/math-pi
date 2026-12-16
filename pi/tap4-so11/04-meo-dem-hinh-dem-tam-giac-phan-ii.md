---
layout: pi_article
issue_slug: "tap4-so11"
volume: 4
issue: 11
year: 2020
slug: "meo-dem-hinh-dem-tam-giac-phan-ii"
section: "Toán của Bi"
title: "“Mẹo” đếm hình: Đếm tam giác (Phần II)"
author: "Nguyễn Thị Nhung (Đại học Thăng Long)"
pages: "20-23"
lang: vi
permalink: /pi/tap4-so11/meo-dem-hinh-dem-tam-giac-phan-ii/
---

Các bạn nhỏ thân mến, trong Tập 4, Số 10 của Tạp chí Pi, chúng ta đã xem xét về chủ đề đếm tam giác và cùng nhau hoàn thành được ba nhiệm vụ. Trong phần tiếp theo này chúng ta tiếp tục với những nhiệm vụ đếm tam giác nhé. Dưới đây là nhiệm vụ thứ tư của chúng ta.

## Bài toán 4. Đếm tam giác khi tam giác có nhiều tam giác con lồng bên trong

**Ví dụ 4.** *Đếm số tam giác trong các hình sau.*

![Hình 18, Hình 19, Hình 20](/public/pi/tap4-so11/figures/fig05-nested-triangles-ex4.svg)

Ta có thể thấy:

- Hình 18 có $$1$$ tam giác màu xanh dương bên trong, tam giác này chia tam giác ban đầu làm $$4$$ tam giác nhỏ, cộng với tam giác ban đầu thì Hình 18 có: $$4 + 1 = 5$$ tam giác.
- Hình 19 có $$2$$ tam giác con bên trong, mỗi một tam giác tạo ra $$4$$ tam giác nhỏ, cộng với hình tam giác ban đầu, thì số tam giác trong Hình 19 là: $$4 + 4 + 1 = 9$$.

Từ đây, các bạn nhỏ đã rút ra được “câu thần chú” chưa? Đơn giản thôi đúng không? Quy luật của ta ở đây là:

> **Quy tắc 4.** *Số tam giác khi tam giác được lồng bên trong những tam giác con bằng số tam giác con nhân với $$4$$ cộng với $$1$$, tức là nếu $$n$$ là số tam giác con bên trong, thì tổng số tam giác là: $$4 \times n + 1$$.*

Với “câu thần chú” này, ta có thể tính được ngay số tam giác trong Hình 20 là: $$4 \times 3 + 1 = 13$$.

Các bạn nhỏ lại tiếp tục tự tìm ra “câu thần chú” qua bài tập sau nhé.

**Bài tập 4.** *Hãy đếm số tam giác trong hai hình dưới đây và rút ra quy luật.*

![Hình 21 và Hình 22](/public/pi/tap4-so11/figures/fig06-nested-triangles-bt4.svg)

Các bạn nhỏ ơi, chúng ta đã đi gần hết chặng đường rồi. Dưới đây là nhiệm vụ cuối cùng. Nhiệm vụ cuối nên sẽ khó hơn một chút. Chúng ta cùng nhau tìm ra “câu thần chú” nhé.

## Bài toán 5. Đếm số tam giác với hoa văn đặc biệt kiểu tam giác

**Ví dụ 5.** *Các hình sau có bao nhiêu tam giác?*

![Hình 23, Hình 24, Hình 25](/public/pi/tap4-so11/figures/fig07-triangular-grid-ex5.svg)

**Lời giải.** Ở đây để tiện cho việc ký hiệu, ta quy ước mỗi tam giác đơn có cạnh kích thước $$1$$ (đơn vị).

Hình 23 là tam giác với cạnh có kích thước $$2$$, chúng ta có thể dễ dàng thấy hình này có $$5$$ tam giác, trong đó có $$4$$ tam giác đơn và $$1$$ tam giác bốn (tam giác $$n$$ là tam giác tạo ra từ $$n$$ tam giác đơn – Xem phần I của bài viết trong Tập 4 Số 10, trang 12).

Hình 24 là tam giác với cạnh có kích thước $$3$$, không mấy khó khăn ta đếm được Hình 24 có $$13$$ tam giác, trong đó có $$9$$ tam giác đơn, $$3$$ tam giác bốn và $$1$$ tam giác chín.

Tuy nhiên, khi kích thước cạnh tăng lên là $$4$$ như Hình 25 hay kích thước cạnh là $$5$$ hoặc nhiều hơn nữa thì việc đếm số tam giác trở nên phức tạp hơn nhiều. Do đó, ta phải nhanh chóng tìm ra “câu thần chú” cho bài toán đếm tam giác dạng này nhé. Với bài toán này, ta sẽ giới thiệu một kiểu đếm mới, đó là đếm theo số tam giác “hướng lên” và “hướng xuống”.

![Tam giác hướng lên và tam giác hướng xuống](/public/pi/tap4-so11/figures/fig08-up-down-triangles.svg)

Ta nhận thấy số tam giác cần đếm bằng tổng số tam giác “hướng lên” và “hướng xuống” trong hình. Bây giờ, ta lập bảng đếm số tam giác “hướng lên” và “hướng xuống” trong Hình 23, Hình 24 và Hình 25 nhé.

**Hình 23 (cạnh kích thước 2):**

| Vị trí | Lên | Xuống | Tổng |
| :--- | :---: | :---: | :---: |
| Kích thước 1 | 3 | 1 | 4 |
| Kích thước 2 | 1 | 0 | 1 |

Tổng toàn bộ: $$4 + 1 = 5$$.

**Hình 24 (cạnh kích thước 3):**

| Vị trí | Lên | Xuống | Tổng |
| :--- | :---: | :---: | :---: |
| Kích thước 1 | 6 | 3 | 9 |
| Kích thước 2 | 3 | 0 | 3 |
| Kích thước 3 | 1 | 0 | 1 |

Tổng toàn bộ: $$9 + 3 + 1 = 13$$.

**Hình 25 (cạnh kích thước 4):**

| Vị trí | Lên | Xuống | Tổng |
| :--- | :---: | :---: | :---: |
| Kích thước 1 | 10 | 6 | 16 |
| Kích thước 2 | 6 | 1 | 7 |
| Kích thước 3 | 3 | 0 | 3 |
| Kích thước 4 | 1 | 0 | 1 |

Tổng toàn bộ: $$16 + 7 + 3 + 1 = 27$$.

Từ bảng liệt kê trên, các bạn đã đoán được quy luật của số tam giác hướng lên và hướng xuống chưa? Chúng ta cùng xem lại qua Hình 25 với tam giác có cạnh kích thước $$4$$ nhé.

- Số tam giác “hướng lên”, liệt kê theo kích thước giảm dần tạo thành dãy có quy luật sau:

$$1 \xrightarrow{+2} 3 \xrightarrow{+3} 6 \xrightarrow{+4} 10$$

Nếu liệt kê theo thứ tự **tăng dần** về kích thước tạo thành dãy có quy luật dưới đây:

$$(1 + 2 + 3 + 4),\ (1 + 2 + 3),\ (1 + 2),\ 1.$$

- Số tam giác “hướng xuống”, liệt kê theo kích thước tăng dần, chính là số tam giác “hướng lên” có thứ tự **chẵn** trong dãy trên:

$$6, \quad 1.$$

Như vậy số tam giác trong Hình 25 là: $$(1 + 3 + 6 + 10) + (1 + 6) = 27$$.

Với quy luật vừa tìm được này, chúng ta cùng đếm xem có bao nhiêu tam giác trong hình tam giác với kích thước cạnh là $$5$$ nhé. Ta lập bảng số tam giác “hướng lên” và “hướng xuống” như sau.

| Vị trí | Lên | Xuống | Tổng |
| :--- | :---: | :---: | :---: |
| Kích thước 1 | 15 | 10 | 25 |
| Kích thước 2 | 10 | 3 | 13 |
| Kích thước 3 | 6 | 0 | 6 |
| Kích thước 4 | 3 | 0 | 3 |
| Kích thước 5 | 1 | 0 | 1 |

Tổng toàn bộ: $$25 + 13 + 6 + 3 + 1 = 48$$.

Đến bây giờ, các bạn đã tìm ra “câu thần chú” cho bài toán đếm hình này chưa? Hơi khó hơn một chút nhỉ? Chúng ta cùng phát biểu nhé.

> **Quy tắc 5.** *Số tam giác tạo ra từ một tam giác với cạnh kích thước $$n$$ có họa tiết kiểu tam giác bằng tổng số tam giác “hướng lên” và tam giác “hướng xuống”, trong đó dãy các tam giác “hướng lên” và “hướng xuống” được liệt kê dưới đây.*
>
> - *Số tam giác “hướng lên” với kích thước cạnh lần lượt là $$1, 2, \dots, n - 1, n$$ tạo thành dãy số có quy luật sau:*
>
> $$(1 + 2 + \dots + n),\ (1 + 2 + \dots + n - 1),\ \dots,\ (1 + 2),\ 1$$
>
> - *Số tam giác “hướng xuống” với kích thước lần lượt là $$1, 2, \dots$$ tạo thành dãy số sau. Dãy này lấy từ các số có thứ tự chẵn trong dãy chỉ số tam giác “hướng lên”:*
>
> $$(1 + 2 + \dots + n - 1),\ (1 + 2 + \dots + n - 3),\ \dots$$

Các bạn nhỏ hãy sử dụng “câu thần chú” ở trên để làm bài tập sau nhé.

**Bài tập 5.** *Hãy đếm xem có bao nhiêu tam giác có được từ tam giác với hoa văn kiểu tam giác ở trên, có kích thước cạnh là $$6, 8$$ và $$10$$.*

---

Các bạn nhỏ thân mến, vậy là chúng ta đã cùng nhau hoàn thành được $$5$$ nhiệm vụ trên chặng đường “đếm tam giác”. Những “câu thần chú” đưa ra thật là thú vị phải không? Các bạn hãy ghi nhớ để khi cần đem ra dùng nhé. Đây không phải đã là tất cả các nhiệm vụ trên chặng đường “đếm tam giác”. Các bạn có thể sẽ gặp những nhiệm vụ mới trên chặng đường này hoặc gặp những nhiệm vụ nào đó trên chặng đường khác. Tuy nhiên, bất cứ khi gặp nhiệm vụ nào, hãy nhớ về cách chúng ta vừa làm cùng nhau. Hãy xuất phát từ những hình có kích thước (số lượng) nhỏ, quan sát, nhận xét và rút ra quy luật. Tất nhiên là ngồi làm và mày mò để rút ra quy luật sẽ là mất thời gian rồi, nhưng đây là những “câu thần chú” vô cùng hiệu nghiệm, giúp chúng ta những lúc cần chỉ việc hô “úm ba la” là kết quả sẽ hiện ra. Một điều quan trọng hơn nữa đó là: Việc chúng ta tư duy tìm ra những “câu thần chú” như thế này sẽ rèn cho chúng ta “bản lĩnh” hơn, từ đó dễ dàng hoàn thành những nhiệm vụ đặt ra trên con đường học toán.

Xin chào và hẹn gặp lại các bạn trong các bài đếm hình vào những số tiếp theo nhé.
