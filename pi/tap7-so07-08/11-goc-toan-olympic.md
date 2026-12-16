---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "11-goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic (OC37–OC39 & OC46–OC48)"
author: "Ban biên tập"
pages: "45–46"
lang: vi
permalink: /pi/tap7-so07-08/11-goc-toan-olympic/
---

## Phần I: Lời giải các bài toán Kỳ thi Toán Georg Mohr (Đan Mạch) — Số 4/2023

### OC37
**Đề bài.** Một con ếch nhảy vào các số nguyên trên trục số. Nếu đang ở một số $$n$$ chẵn, bước tiếp theo nó sẽ nhảy đến số $$\frac{n}{2}$$. Nếu đang ở một số $$n$$ lẻ, nó sẽ nhảy đến số $$n + 5$$. Tại một thời điểm nó nhảy vào số $$25$$. Hỏi trước đó $$3$$ bước nó có thể ở những vị trí nào?

*Lời giải.* Do $$n + 5$$ là chẵn nếu $$n$$ là lẻ nên con ếch luôn nhảy từ một số lẻ đến một số chẵn. Vì vậy:
- Khi con ếch ở một số lẻ $$m$$, trước đó $$1$$ bước nó bắt buộc phải ở số chẵn $$2m$$.
- Khi con ếch ở một số chẵn $$m$$, trước đó $$1$$ bước nó có $$2$$ khả năng: ở số chẵn $$2m$$ hoặc ở số lẻ $$m - 5$$.

Lùi dần từng bước từ số $$25$$:
- Trước đó $$1$$ bước: $$50$$.
- Trước đó $$2$$ bước: $$100$$ hoặc $$45$$.
- Trước đó $$3$$ bước: từ $$100$$ lùi về $$200$$ hoặc $$95$$; từ $$45$$ (số lẻ) lùi về $$90$$.

Vậy trước đó $$3$$ bước có **$$3$$ vị trí** ếch có thể ở là: **$$90, 95$$ và $$200$$**.

---

### OC38
**Đề bài.** Các số $$1, 2, 3, \dots, 16$$ được đặt trong $$16$$ ô vuông xung quanh một bảng ô vuông cỡ $$5 \times 5$$ sao cho tổng của $$5$$ số trên mỗi cạnh của hình vuông là bằng nhau. Tổng nhỏ nhất có thể của bốn số trong các ô vuông ở góc là bao nhiêu?

*Lời giải.* Đặt $$S$$ là tổng của $$4$$ số ở góc và $$a$$ là tổng của các số trên mỗi cạnh của bảng. Khi cộng tổng của cả $$4$$ cạnh lại với nhau, $$4$$ số ở góc được tính hai lần nên:

$$4a = (1 + 2 + \dots + 16) + S = 136 + S.$$

Suy ra $$S$$ phải chia hết cho $$4$$. Tổng của bốn số nhỏ nhất là $$1 + 2 + 3 + 4 = 10$$ (không chia hết cho $$4$$), do đó $$S \ge 12$$.

Ví dụ sau cho thấy $$S = 12$$ có thể đạt được (tổng mỗi cạnh bằng $$37$$, bốn góc là $$2, 3, 6, 1$$ có tổng $$2 + 3 + 6 + 1 = 12$$):

| 2 | 7 | 15 | 10 | 3 |
| :---: | :---: | :---: | :---: | :---: |
| 11 | | | | 12 |
| 14 | | | | 13 |
| 4 | | | | 8 |
| 6 | 5 | 16 | 9 | 1 |

Vậy tổng nhỏ nhất có thể của bốn số ở góc là **$$12$$**.

---

### OC39
**Đề bài.** Cho hình đa giác đều $$9$$ cạnh $$ABCDEFGHI$$. Chứng minh rằng $$AB + AC = AE$$.

![Chứng minh AB + AC = AE trong đa giác đều 9 cạnh ABCDEFGHI](/public/pi/tap7-so07-08/figures/goc-olympic-oc39.svg)

*Lời giải.* Kéo dài các cạnh $$AB, DE, GH$$ để chúng cắt nhau tạo thành tam giác $$XYZ$$ như hình vẽ. Do tính đối xứng của đa giác đều $$9$$ cạnh (mỗi góc ngoài bằng $$40^\circ$$, góc tạo bởi hai cạnh cách nhau hai đỉnh bằng $$60^\circ$$), ta có tam giác $$XYZ$$ đều và các đoạn thẳng $$EA, DB$$ đều song song với $$GH$$.

Do đó $$XDB$$ và $$XEA$$ cũng là các tam giác đều. Từ đó ta nhận được:

$$AE = AX = AB + BX = AB + BD = AB + AC. \quad \blacksquare$$

---

## Phần II: Đề ra kỳ này — Olympic Toán Tuymaada 2022 (Cộng hòa Sakha / Yakutia, Liên bang Nga)

*Các bài toán phù hợp với trình độ học sinh lớp 9–10.*

**OC46.** Arnim và Brentano có một chiếc bình nhỏ đựng $$1500$$ viên kẹo trên bàn và một túi lớn đựng kẹo dự phòng dưới gầm bàn. Họ thay phiên nhau chơi một trò chơi với Arnim bắt đầu trước. Ở mỗi lượt đi, người chơi có thể ăn $$7$$ viên kẹo trong bình hoặc lấy $$6$$ viên kẹo từ túi bên dưới và thêm chúng vào bình. Người chơi không được lấy kẹo trong túi dưới gầm bàn hai lần liên tiếp. Người chơi được tuyên bố là người chiến thắng nếu làm cho chiếc bình rỗng sau lượt chơi của mình. Trong mọi trường hợp khác, nếu một người chơi không thể thực hiện được nước đi trong lượt của mình, trò chơi được tuyên bố là hòa. Liệu người nào có chiến lược để luôn chiến thắng?

**OC47.** Cho $$M$$ là trung điểm của cạnh $$AB$$ trong tam giác đều $$ABC$$, điểm $$D$$ thuộc cạnh $$BC$$ sao cho $$BD : DC = 3 : 1$$. Giả sử $$T$$ là điểm trên đường thẳng đi qua $$C$$ và song song với $$MD$$ sao cho $$\angle CTA = 150^\circ$$. Tìm số đo $$\angle MTD$$.

**OC48.** Cho các số nguyên $$a, b, c$$ và số nguyên tố lẻ $$p$$. Chứng minh rằng tồn tại các số nguyên $$x$$ và $$y$$ sao cho $$p$$ là ước của

$$x^2 + y^2 + ax + by + c.$$
