---
layout: pi_article
issue_slug: "tap8-so07-08"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P791–P800)"
pages: "31–40"
lang: vi
permalink: /pi/tap8-so07-08/09-giai-bai-ky-truoc/
---

## P791. *(Mức B)*

Cho một nhóm $$21$$ thành phố, mỗi thành phố đều có đường bay hai chiều tới ít nhất ba thành phố khác. Chứng minh rằng có một thành phố mà từ đó có thể bay tới bốn thành phố khác.

**Lời giải** *(phỏng theo ý giải của bạn Nguyễn Anh Minh, lớp 10 Toán 1, trường THPT chuyên Quốc học, tỉnh Thừa Thiên – Huế)*.

Dưới đây, ta sẽ gọi mỗi đường bay hai chiều, từ thành phố nọ đến thành phố kia, một cách đơn giản là *đường bay*. Ta sẽ giải bài đã ra bằng phương pháp phản chứng.

Giả sử ngược lại, *không* có thành phố nào có đường bay tới ít nhất $$4$$ thành phố khác. Khi đó, mỗi thành phố chỉ có đường bay tới tối đa $$3$$ thành phố khác. Kết hợp điều này với giả thiết "mỗi thành phố đều có đường bay tới ít nhất $$3$$ thành phố khác", suy ra mỗi thành phố có đường bay tới đúng $$3$$ thành phố khác. Do đó, tổng số đường bay của nhóm $$21$$ thành phố đã cho là:

$$\frac{3 \cdot 21}{2} = 31{,}5 \text{ (đường bay)},$$

là điều vô lý (vì số đường bay phải là một số tự nhiên). Điều vô lý nhận được cho thấy giả sử ở trên là sai; do đó ta có điều phải chứng minh.

**Bình luận và Nhận xét.**
1. Để tránh gây hiểu nhầm, khái niệm "đường bay" trong phát biểu của đề bài nên được thay bằng khái niệm "đường bay thẳng".
2. Bài đã ra là một kết quả được suy ra một cách dễ dàng, đơn giản từ một kết quả cơ bản rất nổi tiếng trong Toán học, thường được gọi là **Bổ đề "bắt tay"**. Bằng ngôn từ hàng không, có thể phát biểu bổ đề đó như sau: *Cho số nguyên dương $$n > 1$$. Giả sử có $$n$$ thành phố mà từ mỗi thành phố đều có đường bay thẳng, hai chiều, tới một số thành phố khác trong chúng (có thể có thành phố có đường bay thẳng tới $$0$$ thành phố khác). Khi đó, số thành phố có đường bay thẳng, hai chiều tới một số lẻ thành phố khác là một số chẵn.*

*Nguyễn Khắc Minh*

## P792. *(Mức B)*

Tìm chữ số đầu tiên khác $$0$$, tính từ phải sang trái, trong biểu diễn thập phân của số $$A = 30!$$.

**Lời giải** *(dựa theo lời giải của bạn Doãn Hải Dương, lớp 7A6, trường THCS Thanh Xuân, Quận Thanh Xuân, TP. Hà Nội)*.

Ta có:

$$\begin{aligned}
1 \cdot 2 \cdot 3 \cdot 4 \cdot 5 \cdot 6 \cdot 7 \cdot 8 \cdot 9 &= 2^6 \cdot 3^4 \cdot 7 \cdot 10, & (1) \\
10 \cdot 15 \cdot 20 \cdot 25 \cdot 30 &= 3^2 \cdot 5^2 \cdot 10^4, & (2) \\
11 \cdot 12 \cdot 13 \cdot 14 \cdot 16 \cdot 17 \cdot 18 \cdot 19 &= 2^8 \cdot 3^3 \cdot 7 \cdot 11 \cdot 13 \cdot 17 \cdot 19, & (3) \\
21 \cdot 22 \cdot 23 \cdot 24 \cdot 26 \cdot 27 \cdot 28 \cdot 29 &= 2^7 \cdot 3^5 \cdot 7^2 \cdot 11 \cdot 13 \cdot 23 \cdot 29. & (4)
\end{aligned}$$

Nhân bốn đẳng thức $$(1), (2), (3), (4)$$ với nhau, vế theo vế, ta được:

$$A = 2^{19} \cdot 3^{14} \cdot 7^4 \cdot 11^2 \cdot 13^2 \cdot 17 \cdot 19 \cdot 23 \cdot 29 \cdot 10^7.$$

Đặt

$$B = 2^{19} \cdot 3^{14} \cdot 7^4 \cdot 11^2 \cdot 13^2 \cdot 17 \cdot 19 \cdot 23 \cdot 29. \qquad (5)$$

Ta có $$A = B \cdot 10^7$$. Dễ thấy $$B$$ không chia hết cho $$5$$; do đó $$B$$ không chia hết cho $$10$$. Vì thế, chữ số tận cùng của $$B$$ là chữ số đầu tiên khác $$0$$, tính từ phải sang trái, trong biểu diễn thập phân của $$A$$.

Từ $$(5)$$, ta có:

$$\begin{aligned}
B &\equiv 2^{19} \cdot 3^{14} \cdot 7^4 \cdot 1^2 \cdot 3^2 \cdot 7 \cdot 9 \cdot 3 \cdot 9 \\
&\equiv 2^{19} \cdot 3^{21} \cdot 7^5 \equiv (2^5)^3 \cdot 2^4 \cdot (3^4)^5 \cdot 3 \cdot 7^4 \cdot 7 \\
&\equiv 2^3 \cdot 6 \cdot 1^5 \cdot 3 \cdot 1 \cdot 7 \equiv 48 \equiv 8 \pmod{10}.
\end{aligned}$$

Do đó, chữ số tận cùng của $$B$$ là $$8$$. Vậy chữ số đầu tiên khác $$0$$, tính từ phải sang trái, trong biểu diễn thập phân của $$A$$ là $$8$$.

*Lưu Thị Thanh Hà*

## P793. *(Mức B)*

Tìm tất cả các số nguyên $$a, b$$ sao cho $$(ax + by)^2$$ chia hết cho $$x^2 + y^2$$, với mọi số nguyên dương $$x, y$$.

**Lời giải** *(của người chấm bài)*.

Giả sử $$a, b$$ là các số nguyên thỏa mãn yêu cầu đề bài. Khi đó, do $$(ax + by)^2$$ chia hết cho $$x^2 + y^2$$ với mọi $$x, y \in \mathbb{N}^*$$, nên với mọi $$t \in \mathbb{N}^*$$, $$(at + b)^2$$ và $$(a + bt)^2$$ cùng chia hết cho $$t^2 + 1$$. $$(1)$$

Do đó

$$(at + b)^2 - (a + bt)^2 = (a^2 - b^2)(t^2 - 1)$$

chia hết cho $$t^2 + 1$$, với mọi $$t \in \mathbb{N}^*$$. Suy ra

$$(a^2 - b^2)(t^2 - 1) + (a^2 - b^2)(t^2 + 1) = 2t^2(a^2 - b^2)$$

chia hết cho $$t^2 + 1$$, với mọi $$t \in \mathbb{N}^*$$. Từ đó, do $$\gcd(t^2, t^2 + 1) = 1$$ với mọi $$t \in \mathbb{N}^*$$, nên $$2(a^2 - b^2)$$ chia hết cho $$t^2 + 1$$ với mọi $$t \in \mathbb{N}^*$$. Điều này cho thấy $$2(a^2 - b^2)$$ có vô số ước nguyên dương. Do đó

$$2(a^2 - b^2) = 0, \quad \text{hay } a^2 = b^2. \qquad (2)$$

Vì thế $$(a + bt)^2 = a^2(t^2 + 1) \pm 2a^2 t$$. $$(3)$$

Từ $$(1)$$ và $$(3)$$, suy ra $$2a^2 t$$ chia hết cho $$t^2 + 1$$ với mọi $$t \in \mathbb{N}^*$$. Mà $$\gcd(t, t^2 + 1) = 1$$ với mọi $$t \in \mathbb{N}^*$$, nên $$2a^2$$ chia hết cho $$t^2 + 1$$ với mọi $$t \in \mathbb{N}^*$$. Vì vậy $$2a^2 = 0$$, hay $$a = 0$$. $$(4)$$

Từ $$(2)$$ và $$(4)$$, suy ra $$a = b = 0$$. Ngược lại, với $$a = b = 0$$, ta có $$(ax + by)^2 = 0$$ chia hết cho $$x^2 + y^2$$ với mọi $$x, y \in \mathbb{N}^*$$.

Vậy tất cả các số nguyên $$a, b$$ thỏa mãn yêu cầu đề bài là $$a = b = 0$$.

*Lưu Thị Thanh Hà*

## P794. *(Mức B)*

Xét các số nguyên dương $$a, b, c$$ thỏa mãn $$2a + 3b + 5c = 100$$. Tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức $$P = abc$$.

**Lời giải** *(dựa theo ý giải của Đáp án do BBT cung cấp)*.

Từ ràng buộc đối với $$a, b, c$$, suy ra

$$1 \le a, b, c \le 46. \qquad (1)$$

- **Tìm giá trị nhỏ nhất của $$P$$.** Ta có:

$$P = (ab - 1)(c - 1) + (a - 1)(b - 1) + a + b + c - 2 \ge a + b + c - 2 \quad (\text{do } (1)).$$

Suy ra

$$5P \ge 5(a + b + c) - 10 = (2a + 3b + 5c) + 3a + 2b - 10 \ge 100 + 3 \cdot 1 + 2 \cdot 1 - 10 = 95.$$

Do đó $$P \ge 19$$. Hơn nữa, với $$a = b = 1, c = 19$$, ta có $$2 \cdot 1 + 3 \cdot 1 + 5 \cdot 19 = 100$$ và $$P = 1 \cdot 1 \cdot 19 = 19$$. Vì vậy giá trị nhỏ nhất của $$P$$ bằng $$19$$.

- **Tìm giá trị lớn nhất của $$P$$.** Theo bất đẳng thức trung bình cộng – trung bình nhân (AM–GM), ta có:

$$P = \frac{2a \cdot 3b \cdot 5c}{30} \le \frac{1}{30}\left(\frac{2a + 3b + 5c}{3}\right)^3 = \frac{100^3}{810} < 1235.$$

Từ đó, do $$abc \in \mathbb{N}^*$$, nên $$P \le 1234$$. $$(2)$$

Nếu $$P = 1234$$, thì do $$1234 = 2 \cdot 617$$ và $$2, 617$$ là các số nguyên tố, nên $$P = 1 \cdot 2 \cdot 617$$ là biểu diễn duy nhất của $$P$$ dưới dạng tích của ba số nguyên dương (tính đến thứ tự của các thừa số). Suy ra $$(a, b, c)$$ là một hoán vị của $$(1, 2, 617)$$, mâu thuẫn với $$(1)$$ (vì $$617 > 46$$). Vì vậy $$P \neq 1234$$, suy ra $$P \le 1233$$. $$(3)$$

Nếu $$P = 1233$$, thì do $$1233 = 3^2 \cdot 137$$ và $$3, 137$$ là các số nguyên tố, nên $$P = 3 \cdot 3 \cdot 137$$ (hoặc $$1 \cdot 9 \cdot 137$$, $$1 \cdot 3 \cdot 411$$, $$1 \cdot 1 \cdot 1233$$) luôn có một thừa số $$\ge 137 > 46$$, mâu thuẫn với $$(1)$$. Vì vậy $$P \neq 1233$$, suy ra $$P \le 1232$$.

Dễ thấy, với $$a = 16, b = 11, c = 7$$, ta có $$2 \cdot 16 + 3 \cdot 11 + 5 \cdot 7 = 100$$ và $$P = 16 \cdot 11 \cdot 7 = 1232$$. Vì vậy giá trị lớn nhất của $$P$$ bằng $$1232$$.

*Nguyễn Khắc Minh*

## P795. *(Mức B)*

Hai bạn Vinh và Tùng, mỗi bạn có $$n$$ tấm thẻ, trên mỗi tấm thẻ có ghi một số nguyên dương trong phạm vi từ $$1$$ đến $$n$$ (trên hai thẻ khác nhau ghi hai số khác nhau). Bạn Hưng có $$n$$ cái hộp trống. Hưng bảo Vinh và Tùng lần lượt bỏ ngẫu nhiên vào mỗi hộp một thẻ của mình. Sau đó, Hưng ghi lên mỗi hộp giá trị tuyệt đối của hiệu hai số được ghi ở hai tấm thẻ có trong hộp. Tùng khẳng định: *"Chắc chắn có hai hộp sẽ được Hưng ghi cùng một số."* Hỏi bạn Tùng nói đúng hay sai trong mỗi trường hợp dưới đây:

a) $$n = 99$$.
b) $$n = 100$$.

**Lời giải** *(dựa theo Đáp án do BBT cung cấp)*.

Theo một thứ tự tùy ý, lần lượt đánh số $$n$$ cái hộp bởi $$1, 2, \dots, n$$. Với mỗi $$k \in \{1; 2; \dots; n\}$$, gọi tấm thẻ có ghi số $$k$$ là *thẻ $$k$$* (gọi là *thẻ chẵn* nếu $$k$$ chẵn, *thẻ lẻ* nếu $$k$$ lẻ).

**a)** Với $$n = 99$$, do từ $$1$$ đến $$99$$ có $$49$$ số nguyên dương chẵn và $$50$$ số nguyên dương lẻ, nên mỗi bạn Vinh và Tùng đều có $$49$$ thẻ chẵn và $$50$$ thẻ lẻ. $$(1)$$

Số được Hưng ghi ở mỗi hộp là một số tự nhiên nằm trong phạm vi từ $$0$$ đến $$98$$. $$(2)$$

Giả sử bạn Tùng nói sai. $$(3)$$ Khi đó, do $$(2)$$, các số được Hưng ghi lên $$99$$ cái hộp sẽ là tất cả $$99$$ số tự nhiên từ $$0$$ đến $$98$$. $$(4)$$

Ta gọi một chiếc hộp là *hộp loại 1* nếu số Hưng ghi lên hộp đó là một số chẵn, và gọi là *hộp loại 2* nếu số Hưng ghi lên hộp đó là một số lẻ. Do từ $$0$$ đến $$98$$ có $$50$$ số tự nhiên chẵn và $$49$$ số tự nhiên lẻ, nên theo $$(4)$$, có $$50$$ hộp loại 1 và $$49$$ hộp loại 2. $$(5)$$

Dễ thấy một hộp là hộp loại 1 khi và chỉ khi hai thẻ được bỏ vào hộp đó cùng chẵn hoặc cùng lẻ; và là hộp loại 2 khi và chỉ khi hai thẻ gồm một thẻ chẵn và một thẻ lẻ. $$(6)$$

Gọi $$x$$ và $$y$$ tương ứng là số thẻ chẵn và số thẻ lẻ mà Vinh đã bỏ vào các hộp loại 1; ta có $$x, y \in \mathbb{N}$$ và $$x + y = 50$$ (do $$(5)$$). $$(7)$$

Do $$(6)$$ nên số thẻ lẻ mà Tùng đã bỏ vào các hộp loại 1 cũng là $$y$$. Vì thế, từ $$(1)$$ suy ra số thẻ lẻ mà Tùng đã bỏ vào các hộp loại 2 là $$50 - y$$. $$(8)$$

Do $$(1)$$ nên số thẻ chẵn Vinh đã bỏ vào các hộp loại 2 là $$49 - x$$. Vì thế, từ $$(6)$$ suy ra số thẻ lẻ mà Tùng đã bỏ vào các hộp loại 2 là $$49 - x$$. $$(9)$$

Từ $$(8)$$ và $$(9)$$, ta được $$50 - y = 49 - x \implies y = x + 1$$. Vì thế $$x + y = 2x + 1$$, mâu thuẫn với $$(7)$$ (vì $$50$$ chẵn còn $$2x + 1$$ lẻ). Mâu thuẫn này cho thấy giả sử $$(3)$$ sai. Vậy bạn Tùng nói đúng.

**b)** Xét tình huống bỏ thẻ vào hộp như sau của Vinh và Tùng:
- Vinh: Với mỗi $$k \in \{1; 2; \dots; 100\}$$, bỏ thẻ $$k$$ vào hộp thứ $$k$$.
- Tùng:
  - Với mỗi $$k = \overline{1, 25}$$, bỏ vào hộp thứ $$k$$ thẻ $$101 - k$$;
  - Với mỗi $$k = \overline{26, 49}$$, bỏ vào hộp thứ $$k$$ thẻ $$100 - k$$;
  - Bỏ vào hộp thứ $$50$$ thẻ $$1$$;
  - Với mỗi $$k = \overline{51, 74}$$, bỏ vào hộp thứ $$k$$ thẻ $$101 - k$$;
  - Bỏ vào hộp thứ $$75$$ thẻ $$75$$;
  - Với mỗi $$k = \overline{76, 100}$$, bỏ vào hộp thứ $$k$$ thẻ $$102 - k$$.

Bằng tính toán trực tiếp, dễ thấy với tình huống bỏ thẻ trên, các số được Hưng ghi lên $$100$$ cái hộp là tất cả $$100$$ số tự nhiên từ $$0$$ đến $$99$$, không có hai hộp nào được ghi cùng một số. Vì vậy, trong trường hợp $$n = 100$$, bạn Tùng nói sai.

*Nguyễn Khắc Minh*

## P796. *(Mức B)*

Cho hai hình vuông $$XYZT$$ và $$PQRS$$ có cạnh bằng nhau. Các cạnh của chúng cắt nhau tạo thành bát giác lồi $$ABCDEFGH$$ như hình vẽ. Chứng minh rằng

$$AB + CD + EF + GH = BC + DE + FG + HA.$$

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-09-p796.svg" alt="Hai hình vuông XYZT và PQRS cắt nhau tạo thành bát giác lồi ABCDEFGH">
  <figcaption>Hình vẽ bài toán P796.</figcaption>
</figure>

**Lời giải** *(dựa theo lời giải của bạn Đặng Ngọc Anh Thơ, lớp 7C, trường THPT chuyên Hà Nội – Amsterdam, TP. Hà Nội)*.

Từ các giả thiết của bài toán, dễ dàng suy ra các tam giác vuông $$XAB, YCD, ZEF, TGH, PCB, QED, RGF, SAH$$ đôi một đồng dạng. Do đó

$$\frac{AB}{XA + XB} = \frac{CD}{YC + YD} = \frac{EF}{ZE + ZF} = \frac{GH}{TG + TH} = \frac{BC}{PB + PC} = \frac{DE}{QD + QE} = \frac{FG}{RF + RG} = \frac{HA}{SH + SA}.$$

Suy ra (theo tính chất của dãy tỷ số bằng nhau):

$$\frac{AB + CD + EF + GH}{XA + XB + YC + YD + ZE + ZF + TG + TH} = \frac{BC + DE + FG + HA}{PB + PC + QD + QE + RF + RG + SH + SA}. \qquad (1)$$

Không mất tính tổng quát, giả sử cạnh của hai hình vuông có độ dài bằng $$1$$. Đặt $$a = AB + CD + EF + GH$$ và $$b = BC + DE + FG + HA$$. Khi đó, do

$$\begin{aligned}
XA + XB + YC + YD + ZE + ZF + TG + TH &= (XY + YZ + ZT + TX) - (BC + DE + FG + HA) = 4 - b, \\
PB + PC + QD + QE + RF + RG + SH + SA &= (PQ + QR + RS + SP) - (AB + CD + EF + GH) = 4 - a, \qquad (2)
\end{aligned}$$

nên $$(1)$$ được viết lại thành:

$$\frac{a}{4 - b} = \frac{b}{4 - a}. \qquad (3)$$

Ta có $$(3) \iff 4a - a^2 = 4b - b^2 \iff (a - b)(a + b - 4) = 0$$. $$(4)$$

Từ $$(2)$$, theo bất đẳng thức tam giác, suy ra $$4 - a > BC + DE + FG + HA = b$$; do đó $$a + b - 4 \neq 0$$. Vì thế, từ $$(4)$$ ta có $$a = b$$, hay

$$AB + CD + EF + GH = BC + DE + FG + HA.$$

*Hạ Vũ Anh*

## P797. *(Mức A)*

Có bao nhiêu bộ sắp thứ tự các số nguyên dương $$(a, b, c)$$ thỏa mãn $$abc = 2023^{2024}$$?

**Lời giải** *(dựa theo lời giải của bạn Nguyễn Tấn Nguyên Chương, lớp 11T1, trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên)*.

Trước hết, ta nhắc lại kết quả quen biết: **Bổ đề.** Với $$n$$ và $$k$$ là các số nguyên dương, phương trình $$x_1 + x_2 + \dots + x_n = k$$ có tất cả $$C_{n+k-1}^k$$ nghiệm tự nhiên.

Vì phân tích chuẩn của $$2023$$ là $$2023 = 7 \cdot 17^2$$, nên phân tích chuẩn của $$2023^{2024}$$ là:

$$2023^{2024} = 7^{2024} \cdot 17^{4048}.$$

Do đó, với $$a, b, c \in \mathbb{N}^*$$, ta có $$abc = 2023^{2024}$$ khi và chỉ khi

$$(a, b, c) = \bigl(7^{\alpha_1}\cdot 17^{\beta_1},\; 7^{\alpha_2}\cdot 17^{\beta_2},\; 7^{\alpha_3}\cdot 17^{\beta_3}\bigr),$$

với $$\alpha_1, \alpha_2, \alpha_3, \beta_1, \beta_2, \beta_3$$ là các số tự nhiên thỏa mãn

$$\alpha_1 + \alpha_2 + \alpha_3 = 2024, \quad (1) \qquad \beta_1 + \beta_2 + \beta_3 = 4048. \quad (2)$$

Gọi $$S_1, S_2$$ tương ứng là tập hợp tất cả các bộ số tự nhiên $$(\alpha_1, \alpha_2, \alpha_3)$$ thỏa mãn $$(1)$$ và $$(\beta_1, \beta_2, \beta_3)$$ thỏa mãn $$(2)$$. Theo Bổ đề trên, $$\lvert S_1 \rvert = C_{2026}^{2024} = C_{2026}^2$$ và $$\lvert S_2 \rvert = C_{4050}^{4048} = C_{4050}^2$$. Do đó số bộ cần tìm là:

$$s = \lvert S_1 \rvert \cdot \lvert S_2 \rvert = C_{2026}^2 \cdot C_{4050}^2.$$

*Nguyễn Khắc Minh*

## P798. *(Mức A)*

Cho $$f(x)$$ là một đa thức hệ số thực, có bậc $$n \ge 2$$. Giả sử rằng $$f(x)$$ có $$n$$ nghiệm thực là $$\alpha_1, \alpha_2, \dots, \alpha_n$$, và $$f'(x)$$ có $$n - 1$$ nghiệm thực là $$\alpha_1', \alpha_2', \dots, \alpha_{n-1}'$$. Chứng minh rằng

$$\prod_{\substack{1 \le k, l \le n \\ k \neq l}} (\alpha_k - \alpha_l) = n^n \times \prod_{\substack{1 \le i \le n \\ 1 \le j \le n-1}} (\alpha_i - \alpha_j').$$

*(Chú ý: Các nghiệm của $$f(x)$$ và $$f'(x)$$ không nhất thiết đôi một phân biệt.)*

**Lời giải** *(dựa theo lời giải của bạn Đỗ Viết Hoàng Long, lớp 11A, trường THPT chuyên Quang Trung, tỉnh Bình Phước)*.

Gọi $$a$$ là hệ số cao nhất của đa thức $$f(x)$$. Khi đó:

$$f(x) = a(x - \alpha_1)(x - \alpha_2)\cdots(x - \alpha_n). \qquad (1)$$

Vì $$f(x)$$ có bậc $$n$$ và hệ số cao nhất $$a$$, nên $$f'(x)$$ có bậc $$n - 1$$ và hệ số cao nhất $$na$$. Do đó

$$f'(x) = na(x - \alpha_1')(x - \alpha_2')\cdots(x - \alpha_{n-1}'),$$

suy ra

$$f'(\alpha_i) = na \cdot \prod_{j=1}^{n-1} (\alpha_i - \alpha_j'), \quad \forall i = 1, 2, \dots, n. \qquad (2)$$

Mặt khác, từ $$(1)$$, theo công thức đạo hàm của tích, ta có $$f'(x) = a \cdot \sum_{i=1}^n \prod_{\substack{j=1 \\ j \neq i}}^n (x - \alpha_j)$$, nên

$$f'(\alpha_i) = a \cdot \prod_{\substack{j=1 \\ j \neq i}}^n (\alpha_i - \alpha_j), \quad \forall i = 1, 2, \dots, n. \qquad (3)$$

Từ $$(2)$$ và $$(3)$$, suy ra

$$\prod_{\substack{j=1 \\ j \neq i}}^n (\alpha_i - \alpha_j) = n \cdot \prod_{j=1}^{n-1} (\alpha_i - \alpha_j'), \quad \forall i = 1, 2, \dots, n. \qquad (4)$$

Ở $$(4)$$, cho $$i$$ lần lượt nhận các giá trị từ $$1$$ đến $$n$$, rồi nhân $$n$$ đẳng thức thu được với nhau vế theo vế, ta có đẳng thức cần chứng minh.

*Trần Nam Dũng*

## P799. *(Mức A)*

Tìm tất cả các số nguyên tố $$p$$ thỏa mãn

$$\sum_{i=1}^{\left[\frac{p}{2}\right]} i \cdot C_p^i \equiv 0 \pmod{p^2}.$$

**Lời giải** *(dựa theo lời giải của bạn Nguyễn Thành Trung, lớp 11 Toán, trường THPT chuyên Hùng Vương, tỉnh Phú Thọ)*.

Trước hết, ta nhắc lại **Bổ đề:** Với mọi số nguyên tố $$p$$, luôn có $$C_{p-1}^k \equiv (-1)^k \pmod{p}$$ với mọi số nguyên dương $$k < p$$.

Với $$i$$ là số nguyên dương tùy ý ($$1 \le i \le p - 1$$), ta có:

$$i \cdot C_p^i = i \cdot \frac{p!}{i!(p-i)!} = p \cdot \frac{(p-1)!}{(i-1)!(p-i)!} = p \cdot C_{p-1}^{i-1}.$$

Do đó

$$\sum_{i=1}^{\left[\frac{p}{2}\right]} i \cdot C_p^i = p \cdot \sum_{i=1}^{\left[\frac{p}{2}\right]} C_{p-1}^{i-1}.$$

Vì thế

$$\begin{aligned}
\sum_{i=1}^{\left[\frac{p}{2}\right]} i \cdot C_p^i \equiv 0 \pmod{p^2}
&\iff \sum_{i=1}^{\left[\frac{p}{2}\right]} C_{p-1}^{i-1} \equiv 0 \pmod{p} \\
&\iff \sum_{i=1}^{\left[\frac{p}{2}\right]} (-1)^{i-1} \equiv 0 \pmod{p} \quad (\text{theo Bổ đề}) \\
&\iff \left[\frac{p}{2}\right] \equiv 0 \pmod{2} \\
&\iff p \equiv 1 \pmod{4} \quad (\text{do } p \text{ là số nguyên tố}).
\end{aligned}$$

Vậy tất cả các số nguyên tố thỏa mãn yêu cầu đề bài là các số nguyên tố có dạng $$4k + 1$$ ($$k \in \mathbb{N}^*$$).

*Nguyễn Khắc Minh*

## P800. *(Mức A)*

Cho tứ giác lồi $$ABCD$$ có $$AB + CD > BC + DA$$. Các đường chéo $$AC, BD$$ cắt nhau tại $$O$$. Gọi $$x, y, z, t$$ tương ứng là khoảng cách từ điểm $$O$$ đến các đường thẳng $$AB, BC, CD, DA$$. Chứng minh rằng

$$\frac{1}{x} + \frac{1}{z} > \frac{1}{y} + \frac{1}{t}.$$

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-09-p800.svg" alt="Tứ giác lồi ABCD có giao điểm hai đường chéo O và các khoảng cách x, y, z, t">
  <figcaption>Hình vẽ bài toán P800.</figcaption>
</figure>

**Lời giải** *(dựa theo Đáp án do BBT cung cấp)*.

Đặt $$AB = a, BC = b, CD = c, DA = d$$, $$OA = k, OB = l, OC = m, OD = n$$ và $$\angle AOB = \alpha$$. Gọi $$S_a, S_b, S_c, S_d$$ tương ứng là diện tích của các tam giác $$AOB, BOC, COD, DOA$$. Khi đó, bất đẳng thức cần chứng minh có thể viết lại dưới dạng:

$$\frac{a}{S_a} + \frac{c}{S_c} > \frac{b}{S_b} + \frac{d}{S_d}. \qquad (1)$$

Dễ thấy $$\frac{S_a}{S_d} = \frac{l}{n} = \frac{S_b}{S_c}$$ và $$\frac{S_a}{S_b} = \frac{k}{m} = \frac{S_d}{S_c}$$ $$(2)$$, suy ra

$$\frac{S_a}{S_c} = \frac{kl}{mn} \quad \text{và} \quad \frac{S_d}{S_b} = \frac{kn}{lm}. \qquad (3)$$

Áp dụng định lý cosin lần lượt cho các tam giác $$AOB, BOC, COD, DOA$$, ta được:

$$\begin{aligned}
a^2 &= k^2 + l^2 - 2kl\cos\alpha = k^2 + l^2 - 4S_a\cot\alpha, \\
b^2 &= l^2 + m^2 + 2lm\cos\alpha = l^2 + m^2 + 4S_b\cot\alpha, \\
c^2 &= m^2 + n^2 - 2mn\cos\alpha = m^2 + n^2 - 4S_c\cot\alpha, \\
d^2 &= n^2 + k^2 + 2nk\cos\alpha = n^2 + k^2 + 4S_d\cot\alpha.
\end{aligned}$$

Suy ra $$4(S_a + S_b + S_c + S_d)\cot\alpha = -a^2 + b^2 - c^2 + d^2$$. $$(4)$$

Tiếp theo, ta có:

$$\begin{aligned}
S_a S_c\left(\frac{a}{S_a} + \frac{c}{S_c}\right)^2 - S_b S_d\left(\frac{b}{S_b} + \frac{d}{S_d}\right)^2
&= \frac{S_c}{S_a}a^2 + \frac{S_a}{S_c}c^2 + 2ac - \frac{S_d}{S_b}b^2 - \frac{S_b}{S_d}d^2 - 2bd \\
&= \left(\frac{S_c k^2}{S_a} - \frac{S_d m^2}{S_b}\right) + \left(\frac{S_c l^2}{S_a} - \frac{S_b n^2}{S_d}\right) \\
&\quad + \left(\frac{S_a m^2}{S_c} - \frac{S_b k^2}{S_d}\right) + \left(\frac{S_a n^2}{S_c} - \frac{S_d l^2}{S_b}\right) \\
&\quad - 4(S_c + S_a + S_d + S_b)\cot\alpha + 2(ac - bd) \\
&= -4(S_a + S_b + S_c + S_d)\cot\alpha + 2(ac - bd) \quad (\text{do } (3)) \\
&= (a^2 - b^2 + c^2 - d^2) + 2(ac - bd) \quad (\text{theo } (4)) \\
&= (a + c)^2 - (b + d)^2.
\end{aligned}$$

Từ đó, do $$a + c > b + d$$ (giả thiết) và $$S_a S_c = S_b S_d > 0$$ (theo $$(2)$$), suy ra

$$\left(\frac{a}{S_a} + \frac{c}{S_c}\right)^2 > \left(\frac{b}{S_b} + \frac{d}{S_d}\right)^2 \implies \frac{a}{S_a} + \frac{c}{S_c} > \frac{b}{S_b} + \frac{d}{S_d}.$$

$$(1)$$ được chứng minh; và vì thế ta có điều phải chứng minh.

**Bình luận và Nhận xét.** Theo thầy Trần Quang Hùng (giáo viên trường THPT chuyên KHTN, Đại học KHTN – ĐHQG Hà Nội), bài đã ra là một hệ quả trực tiếp của hệ thức của Larry Hoehn (*"A New Formula Concerning the Diagonals and Sides of a Quadrilateral"*, *Forum Geometricorum*, Vol. 11 (2011), tr. 211–212): với $$PA = e, PB = f, PC = g, PD = h$$,

$$efgh(a + b + c + d)(a + c - b - d) = (agh + cef + beh + dfg)(agh + cef - beh - dfg).$$

*Hạ Vũ Anh*

---

### Danh sách học sinh có lời giải đúng

**Khối THCS**
- Trường THCS Nguyễn Thái Bình, TP. Cà Mau, tỉnh Cà Mau: *Lê Nguyễn Hoàng Nhật Đình* (lớp 9C; P792).
- Trường THPT chuyên Hà Nội – Amsterdam, TP. Hà Nội: *Đặng Ngọc Anh Thơ* (lớp 7C; P796).
- Trường THCS Thanh Xuân, Quận Thanh Xuân, TP. Hà Nội: *Doãn Hải Dương* (lớp 7A6; P792, P793).

**Khối THPT**
- Trường THPT chuyên Quang Trung, tỉnh Bình Phước: *Đỗ Viết Hoàng Long* (lớp 11A; P792, P793, P794, P798, P799).
- Trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp: *Trần Thị Phương Thảo* (lớp 10T1; P796).
- Trường THPT Chi Lăng, tỉnh Gia Lai: *Phan Trịnh Nguyên* (lớp 11A1; P798).
- Trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh: *Trần Minh Hoàng* (lớp 11T1; P800).
- Trường THPT chuyên Hùng Vương, tỉnh Phú Thọ: *Nguyễn Phúc Hưng* (lớp 11 chuyên Toán; P798), *Nguyễn Thành Trung* (lớp 11 chuyên Toán; P794, P799).
- Trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên: *Nguyễn Tấn Nguyên Chương* (lớp 11T1; P797, P799).
- Trường THPT chuyên Quốc học Huế, tỉnh Thừa Thiên – Huế: *Nguyễn Anh Minh* (lớp 10 Toán 1; P791, P799).
- Trường THPT chuyên Tự nhiên, ĐH Khoa học Tự nhiên – ĐHQG Hà Nội: *Vương Khánh Toàn* (lớp 11A1 Toán; P798, P799).
