---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "03-hai-bang-cuop-bi-tom-gon"
section: "Toán của Bi"
title: "Hai băng cướp bị tóm gọn"
author: "Gia Dương"
pages: "8, 28"
lang: vi
permalink: /pi/tap7-so07-08/03-hai-bang-cuop-bi-tom-gon/
---

## Đề bài

Cảnh sát khu rừng vừa tóm gọn hai băng cướp khét tiếng: băng **Báo đen** gồm $$10$$ tên và băng **Mèo rừng** gồm $$19$$ tên. Cả $$29$$ tên cướp bị bắt ngồi thành một hàng ngang trên một chiếc ghế dài.

Biết rằng **mỗi tên Mèo rừng đều ngồi cạnh ít nhất một tên Báo đen béo hơn nó**. Hãy chứng minh rằng khi đó, **cả $$10$$ tên Báo đen đều ngồi cạnh ít nhất một tên Mèo rừng gầy hơn nó**.

---

## Lời giải *(tr. 28)*

Giả sử phản chứng rằng không phải cả $$10$$ tên Báo đen đều ngồi cạnh một tên Mèo rừng gầy hơn nó. Khi đó, tồn tại ít nhất một tên Báo đen mà hai vị trí kề bên (hoặc một vị trí nếu ngồi đầu ghế) không có tên Mèo rừng nào gầy hơn nó.

Ta đánh dấu tất cả những tên Báo đen có ngồi cạnh ít nhất một tên Mèo rừng gầy hơn mình. Theo giả sử phản chứng, số tên Báo đen được đánh dấu không vượt quá $$10 - 1 = 9$$ tên.

Xét một tên Mèo rừng bất kỳ trong $$19$$ tên. Theo đề bài, nó ngồi cạnh một tên Báo đen béo hơn nó. Nói cách khác, tên Báo đen đó lại ngồi cạnh một tên Mèo rừng gầy hơn mình, tức là **tên Báo đen đó phải được đánh dấu**.

Như vậy, mỗi tên Mèo rừng đều phải ngồi ngay cạnh (bên trái hoặc bên phải) ít nhất một tên Báo đen được đánh dấu.

Mặt khác, mỗi tên Báo đen được đánh dấu chỉ có tối đa $$2$$ chỗ ngồi kề bên (một bên trái và một bên phải). Do có tối đa $$9$$ tên Báo đen được đánh dấu, tổng số chỗ ngồi kề bên chúng không thể vượt quá:

$$9 \times 2 = 18 \text{ (chỗ)}.$$

Điều này mâu thuẫn vì có tới $$19$$ tên Mèo rừng phải ngồi vào các chỗ kề bên đó ($$19 > 18$$).

Vậy giả sử phản chứng là sai; suy ra **mỗi tên trong số $$10$$ tên Báo đen đều ngồi cạnh ít nhất một tên Mèo rừng gầy hơn nó**. $$\blacksquare$$
