---
layout: pi_article
issue_slug: "tap7-so05"
volume: 7
issue: "5"
year: 2023
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic"
pages: "38–39"
lang: vi
permalink: /pi/tap7-so05/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày với các bạn lời giải của các bài toán trong kỳ thi Olympic Toán học Trẻ của Vương quốc Anh năm học 2022, đăng trong số báo 1 – 2/2023.

**OC31.** Bốn góc trong một tứ giác có số đo là các số tự nhiên có $$2$$ chữ số $$\overline{ab}^\circ, \overline{cd}^\circ, \overline{bd}^\circ, \overline{ac}^\circ$$ như trong hình vẽ. Tìm tất cả các khả năng có thể của tập hợp bốn góc trên.

![Hình vẽ bài OC31](/public/pi/tap7-so05/figures/fig-12-oc31.svg)

*Lời giải.* Do tổng bốn góc trong tứ giác bằng $$360^\circ$$, ta có

$$10a + b + 10a + c + 10b + d + 10c + d = 20a + 11b + 11c + 2d = 360. \tag{1}$$

Nhận xét rằng nếu $$a \le 7$$ thì tổng trong $$(1)$$ không vượt quá $$20 \times 7 + 11 \times 9 + 11 \times 9 + 2 \times 9 = 356$$. Do đó $$a$$ chỉ có thể nhận giá trị $$8$$ hoặc $$9$$. Do $$b$$ và $$c$$ có thể đổi vai trò cho nhau mà đáp án không thay đổi, ta có thể giả sử $$b \ge c$$.

- *Trường hợp I:* $$a = 8$$. Vì trong bốn góc phải có một góc không bé hơn $$90^\circ$$ nên $$b = 9$$. Phương trình $$(1)$$ trở thành $$11c + 2d = 101$$ và chỉ có nghiệm duy nhất là $$c = 9, d = 1$$.
- *Trường hợp II:* $$a = 9$$. Nếu $$b \le 7$$ thì tổng trong $$(1)$$ không vượt quá $$20 \times 9 + 11 \times 7 + 11 \times 7 + 2 \times 9 = 352 < 360$$ vô lý. Vậy $$b = 8$$ hoặc $$b = 9$$.
  - *Trường hợp IIa:* $$b = 8$$. Phương trình $$(1)$$ trở thành $$11c + 2d = 92$$. Do $$c \le b = 8$$, nên ta chỉ có nghiệm duy nhất $$c = 8, d = 2$$.
  - *Trường hợp IIb:* $$b = 9$$. Phương trình $$(1)$$ trở thành $$11c + 2d = 81$$. Dễ thấy phương trình chỉ có nghiệm duy nhất $$c = 7, d = 2$$.

Tóm lại, có ba bộ bốn góc thỏa mãn bài toán: $$\{89, 89, 91, 91\}$$, $$\{98, 98, 82, 82\}$$, $$\{99, 97, 92, 72\}$$.

---

**OC32.** Cho hình ngũ giác đều $$ABCDE$$. Vẽ hai đường tròn: một có tâm $$A$$ và bán kính $$AB$$, và hình kia có tâm $$B$$ và bán kính $$BA$$. Gọi $$X$$ là giao điểm bên trong ngũ giác của hai đường tròn. Hỏi số đo của $$\angle DEX$$ bằng bao nhiêu?

*Lời giải.* Do $$AX, BX, AB$$ đều là bán kính của hai đường tròn nên chúng bằng nhau. Như vậy $$ABX$$ là tam giác đều. Vì mỗi góc trong ngũ giác đều bằng $$\frac{540^\circ}{5} = 108^\circ$$, ta có $$\angle EAX = 108^\circ - 60^\circ = 48^\circ$$.

![Hình vẽ bài OC32](/public/pi/tap7-so05/figures/fig-12-oc32.svg)

Mặt khác, tam giác $$AEX$$ cân tại $$A$$, nên $$\angle AEX = \frac{180^\circ - 48^\circ}{2} = 66^\circ$$. Ta nhận được $$\angle DEX = 108^\circ - 66^\circ = 42^\circ$$.

---

**OC33.** Seth làm $$n$$ viên xúc xắc giống hệt nhau bằng cách gấp $$n$$ bản giống như trong hình bên. Sau đó, anh ta xếp lần lượt các viên xúc xắc chồng lên nhau thành một hình tháp thẳng đứng. Biết rằng tổng số chấm ở mỗi một trong bốn mặt xung quanh của tháp xúc xắc đều là số lẻ. Hỏi các giá trị có thể của $$n$$ là bao nhiêu?

![Bản trải viên xúc xắc OC33](/public/pi/tap7-so05/figures/fig-12-oc33-net.svg)

*Lời giải.* Giả sử tổng số chấm trên $$n$$ ô của mặt đằng trước của tháp xúc xắc là $$T$$ và của mặt đằng sau là $$S$$. Do tổng $$2$$ ô trên $$2$$ mặt đối diện của mỗi viên xúc xắc bằng $$7$$, ta có $$T + S = 7n$$. Theo đầu bài thì cả $$T$$ và $$S$$ đều lẻ nên $$n$$ phải chẵn.

Ta sẽ chứng minh rằng với mọi $$n$$ chẵn ta đều có thể xếp được một tháp xúc xắc như vậy. Trước tiên ta xếp $$n$$ viên xúc xắc theo hướng giống hệt nhau thành một tháp có mỗi mặt gồm toàn các số giống nhau. Sau đó ta xoay viên xúc xắc ở trên cùng đi sao cho các mặt trước, sau đổi chỗ cho nhau và các mặt trái, phải cũng đổi chỗ cho nhau.

Bên dưới là hình minh họa trong trường hợp $$n = 4$$. Như vậy, tổng các chấm trên mỗi mặt của tháp có dạng $$(n - 1)a + 7 - a = (n - 2)a + 7$$ luôn là số lẻ. Do đó có thể xếp được tháp xúc xắc khi và chỉ khi $$n$$ chẵn.

![Tháp 4 viên xúc xắc OC33](/public/pi/tap7-so05/figures/fig-12-oc33-tower.svg)

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic toán học trẻ của Thổ Nhĩ Kỳ. Các bài toán này phù hợp với trình độ học sinh lớp 8 – 10.

**OC40.** Cho $$x, y, z$$ là các số thực dương với $$x \le 1$$. Chứng minh rằng

$$xy + y + 2z \ge 4\sqrt{xyz}.$$

**OC41.** Trong một trường có $$101$$ học sinh, mỗi học sinh có ít nhất một người bạn thân trong số các học sinh khác trong trường. Chứng minh rằng với mọi số nguyên $$n, 1 < n < 101$$, ta có thể chọn một nhóm $$n$$ học sinh trong trường này sao cho mỗi học sinh được chọn có ít nhất một bạn thân trong số các học sinh khác được chọn. (Biết rằng nếu $$A$$ là bạn thân của $$B$$ thì $$B$$ cũng là bạn thân của $$A$$).

**OC42.** Cho $$m, n, a, k$$ là các số nguyên dương và $$k > 1$$ sao cho đẳng thức sau thỏa mãn

$$5^m + 63n + 49 = a^k.$$

Tìm giá trị nhỏ nhất của $$k$$.
