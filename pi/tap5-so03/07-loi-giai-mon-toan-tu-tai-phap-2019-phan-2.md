---
layout: pi_article
issue_slug: "tap5-so03"
volume: 5
issue: "3"
year: 2021
slug: "07-loi-giai-mon-toan-tu-tai-phap-2019-phan-2"
section: "Các kỳ thi Toán"
title: "Lời giải bài thi môn Toán dành cho học sinh phân ban Khoa học trong kỳ thi Tú tài nước Pháp năm 2019 (Phần II)"
author: "Bùi Văn Biên"
pages: "52–57"
lang: vi
permalink: /pi/tap5-so03/07-loi-giai-mon-toan-tu-tai-phap-2019-phan-2/
---

*Bùi Văn Biên (Nice, Cộng hòa Pháp).*

## Bài 3 (4 điểm): Dành cho tất cả các thí sinh

*Năm câu hỏi của bài toán này là độc lập với nhau.*

Kiểm tra tính đúng sai của các mệnh đề sau. Những câu trả lời không kèm theo chứng minh sẽ không được tính điểm, những câu hỏi không có câu trả lời sẽ không bị trừ điểm.

**1.** Trong tập các số phức $$\mathbb{C}$$, xét phương trình $$(E) : z^2 - 2\sqrt{3}z + 4 = 0$$. Ký hiệu $$A$$ và $$B$$ là các điểm trong mặt phẳng phức có tọa độ là các nghiệm của phương trình $$(E)$$.

**Mệnh đề 1:** Tam giác $$OAB$$ là tam giác đều.

**2.** Ký hiệu $$u$$ là số phức: $$u = \sqrt{3} + i$$ và ký hiệu $$\bar{u}$$ là liên hợp của nó.

**Mệnh đề 2:** $$u^{2019} + \bar{u}^{2019} = 2^{2019}$$.

**3.** Với mỗi số nguyên dương $$n$$, xét hàm số $$f_n$$ xác định trên khoảng $$[0, +\infty)$$ bởi công thức:

$$f_n(x) = x e^{-nx+1}.$$

**Mệnh đề 3:** Với mọi số nguyên dương $$n$$, hàm số $$f_n$$ có một giá trị lớn nhất.

**4.** Ký hiệu $$\mathcal{C}$$ là đồ thị của hàm số $$f$$ xác định trên $$\mathbb{R}$$ bởi công thức $$f(x) = \cos(x) e^{-x}$$.

**Mệnh đề 4:** Đồ thị $$\mathcal{C}$$ có một tiệm cận tại $$+\infty$$.

**5.** Cho $$A$$ là một số thực dương khác không. Xét thuật toán sau:

```text
I <- 0
While 2^I <= A
    I <- I + 1
End While
```

Giả sử rằng biến $$I$$ nhận giá trị 15 sau khi kết thúc thuật toán.

**Mệnh đề 5:** $$15 \ln(2) \le \ln(A) \le \ln(2)$$.

### Lời giải

**1.** Xét phương trình $$(E)$$, ta có:

$$\Delta = (2\sqrt{3})^2 - 4 \times 1 \times 4 = -4 < 0.$$

Do đó phương trình $$(E)$$ có hai nghiệm phức phân biệt và là liên hợp của nhau:

$$z_A = \frac{2\sqrt{3} - i\sqrt{4}}{2} = \sqrt{3} - i \quad \text{và} \quad z_B = \sqrt{3} + i.$$

Áp dụng công thức tính độ dài ta được:

$$OA = \lvert z_A \rvert = \sqrt{(\sqrt{3})^2 + (-1)^2} = 2,$$

$$OB = \lvert z_B \rvert = \sqrt{(\sqrt{3})^2 + 1^2} = 2,$$

$$AB = \lvert z_B - z_A \rvert = \lvert \sqrt{3} + i - (\sqrt{3} - i) \rvert = \lvert 2i \rvert = \sqrt{0^2 + 2^2} = 2.$$

Vì $$OA = OB = AB$$ nên $$OAB$$ là tam giác đều. Ta kết luận rằng **mệnh đề 1 đúng**.

**2.** Ta biểu diễn số phức $$u$$ dưới dạng hàm mũ, $$\lvert u \rvert = \sqrt{(\sqrt{3})^2 + 1^2} = 2$$ và:

$$u = 2\left(\frac{\sqrt{3}}{2} + i\frac{1}{2}\right) = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) = 2e^{i\frac{\pi}{6}}.$$

Từ đó ta thu được: $$u^{2019} = 2^{2019} e^{\frac{2019i\pi}{6}}$$. Mặt khác, $$2019 = 6 \times 336 + 3$$, lũy thừa 2019 của $$u$$ được rút gọn như sau:

$$u^{2019} = 2^{2019} e^{i 336\pi + \frac{i\pi}{2}} = 2^{2019} e^{i 336\pi} e^{\frac{i\pi}{2}} = 2^{2019} \times 1 \times i = 2^{2019}i.$$

Từ đó ta suy ra:

$$u^{2019} + \bar{u}^{2019} = 2^{2019}i - 2^{2019}i = 0 \neq 2^{2019}.$$

Do đó **mệnh đề 2 sai**.

**3.** Với mọi $$n \ge 1$$, xét các hàm số $$u : x \mapsto x$$ và $$v : x \mapsto e^{-nx+1}$$. Chúng được định nghĩa và có đạo hàm trên khoảng $$[0; +\infty)$$. Vì $$f_n = u \times v$$, nên áp dụng tính chất đạo hàm của một tích ta suy ra hàm số $$f_n$$ có đạo hàm trên khoảng $$[0; +\infty)$$ và đạo hàm được cho bởi:

$$f_n'(x) = e^{-nx+1} + x \times (-n) \times e^{-nx+1} = e^{-nx+1}(1 - nx) \quad \forall x \in [0; +\infty).$$

Vì hàm số mũ luôn dương nên ta có:

$$f_n'(x) > 0 \iff 1 - nx > 0 \iff x < \frac{1}{n}, \quad \text{và} \quad f_n'(x) = 0 \iff x = \frac{1}{n}.$$

Từ đó ta có bảng biến thiên của hàm số $$f_n$$ trên $$[0; +\infty)$$ (với $$f_n'(x) > 0$$ trên $$\left[0; \frac{1}{n}\right)$$, $$f_n'\left(\frac{1}{n}\right) = 0$$ và $$f_n'(x) < 0$$ trên $$\left(\frac{1}{n}; +\infty\right)$$): hàm số đồng biến trên $$\left[0; \frac{1}{n}\right]$$ và nghịch biến trên $$\left[\frac{1}{n}; +\infty\right)$$.

Qua đó ta thấy rằng với mỗi $$n \ge 1$$, hàm số $$f_n$$ đạt giá trị lớn nhất tại hoành độ $$x = \frac{1}{n}$$. Ta kết luận **mệnh đề 3 là đúng**.

**4.** Với mọi số thực $$x$$, ta có: $$\lvert f(x) \rvert = \lvert \cos x \rvert e^{-x} \le e^{-x}$$, bởi vì $$\lvert \cos x \rvert \le 1$$ và $$e^{-x} > 0$$. Do đó, theo định lý giới hạn kẹp, ta suy ra:

$$\lim_{x \to +\infty} f(x) = 0.$$

Nói cách khác đồ thị hàm số $$f$$ có tiệm cận ngang là đường thẳng có phương trình $$y = 0$$ (nghĩa là trục hoành $$(Ox)$$). Ta khẳng định rằng **mệnh đề 4 là đúng**.

**5.** Từ kết quả cuối cùng của thuật toán $$I = 15$$ ta suy ra: $$2^{14} \le A$$ và $$2^{15} > A$$, hay viết theo cách khác: $$2^{14} \le A < 2^{15}$$. Áp dụng tính tăng nghiêm ngặt của hàm số logarit trên khoảng $$(0; +\infty)$$, ta được: $$14\ln(2) \le \ln(A) < 15\ln(2)$$. Từ đó ta kết luận **mệnh đề 5 sai**.

---

## Bài 4 (5 điểm): Dành cho các thí sinh không theo chương trình chuyên sâu

*Hai phần A và B có thể được làm một cách độc lập.*

Xét một hình lập phương $$ABCDEFGH$$ với cạnh bằng 1. Gọi $$I$$ là trung điểm của đoạn thẳng $$EF$$, $$J$$ là trung điểm của đoạn thẳng $$EH$$ và $$K$$ là một điểm trên đoạn thẳng $$AD$$ sao cho $$\overrightarrow{AK} = \frac{1}{4}\overrightarrow{AD}$$. Ký hiệu $$P$$ là mặt phẳng đi qua $$I$$ và song song với mặt phẳng $$(FHK)$$.

### Phần A

Trong phần này, thí sinh dựng hình trực tiếp không cần phải giải thích trên hình nằm trong phần phụ lục và phải nộp cùng với bài thi.

1. Mặt phẳng $$(FHK)$$ cắt đường thẳng $$AE$$ tại một điểm $$M$$. Dựng điểm $$M$$.
2. Dựng thiết diện của hình lập phương khi cắt bởi mặt phẳng $$P$$.

### Phần B

Trong phần này, xét hệ tọa độ vuông góc $$(A; \overrightarrow{AB}, \overrightarrow{AD}, \overrightarrow{AE})$$. Nhắc lại rằng $$P$$ là mặt phẳng đi qua $$I$$ và song song với mặt phẳng $$(FHK)$$.

1. a) Chứng minh rằng vectơ $$\vec{n}(4; 4; -3)$$ là vectơ pháp tuyến của mặt phẳng $$(FHK)$$.
   b) Từ đó suy ra rằng một phương trình của mặt phẳng $$(FHK)$$ là: $$4x + 4y - 3z - 1 = 0$$.
   c) Xác định một phương trình của mặt phẳng $$P$$.
   d) Hãy tính các tọa độ của giao điểm $$M'$$ của mặt phẳng $$P$$ và đường thẳng $$AE$$.

2. Ký hiệu $$\Delta$$ là đường thẳng đi qua điểm $$E$$ và vuông góc với mặt phẳng $$P$$.
   a) Xác định một phương trình tham số của đường thẳng $$\Delta$$.
   b) Tính các tọa độ của điểm $$L$$, giao điểm của đường thẳng $$\Delta$$ và mặt phẳng $$(ABC)$$.
   c) Vẽ đường thẳng $$\Delta$$ trên hình trong phụ lục và nộp cùng bài thi.
   d) Hai đường thẳng $$\Delta$$ và $$(BF)$$ có cắt nhau không? Câu hỏi tương tự với hai đường thẳng $$\Delta$$ và $$(CG)$$? Giải thích tại sao.

### Lời giải

**Phần A**

1. Đường thẳng $$(HK)$$ thuộc mặt phẳng $$(FHK)$$ và cùng nằm trong mặt phẳng $$(ADHE)$$ với đường thẳng $$(AE)$$. Vì $$(AE)$$ không thuộc mặt phẳng $$(FHK)$$, nên điểm $$M$$ cần tìm chính là giao điểm của $$(AE)$$ và $$(HK)$$.

2. Vì điểm $$M$$ thuộc mặt phẳng $$(FHK)$$ nên thiết diện của hình lập phương được cắt bởi mặt phẳng $$(FHK)$$ cũng chính là phần được cắt bởi mặt phẳng $$(MFH)$$. Bằng cách vẽ các đường thẳng qua $$I$$ song song với $$(FH)$$, $$(FM)$$ và đường thẳng qua $$J$$ song song với $$(HK)$$ ta thu được thiết diện của hình lập phương được cắt bởi mặt phẳng $$P$$.

**Phần B**

1. a) Từ hệ tọa độ chuẩn $$(A; \overrightarrow{AB}, \overrightarrow{AD}, \overrightarrow{AE})$$ đã chọn, ta suy ra tọa độ của những điểm sau: $$A(0; 0; 0)$$, $$B(1; 0; 0)$$, $$D(0; 1; 0)$$, $$E(0; 0; 1)$$, $$F(1; 0; 1)$$ và $$H(0; 1; 1)$$. Theo bài ra $$\overrightarrow{AK} = \frac{1}{4}\overrightarrow{AD}$$, do đó tọa độ điểm $$K$$ là $$\left(0; \frac{1}{4}; 0\right)$$. Từ đó suy ra

$$\overrightarrow{FH} = (0 - 1; 1 - 0; 1 - 1) = (-1; 1; 0) \quad \text{và} \quad \overrightarrow{FK} = \left(0 - 1; \frac{1}{4} - 0; 0 - 1\right) = \left(-1; \frac{1}{4}; -1\right).$$

Vì $$\frac{-1}{-1} \neq \frac{1}{1/4}$$ nên hai vectơ $$\overrightarrow{FH}$$ và $$\overrightarrow{FK}$$ không cùng phương và do đó tạo thành hai vectơ chỉ phương của mặt phẳng $$(FHK)$$. Hơn nữa:

$$\vec{n} \cdot \overrightarrow{FH} = 4 \times (-1) + 4 \times 1 + (-3) \times 0 = 0,$$

$$\vec{n} \cdot \overrightarrow{FK} = 4 \times (-1) + 4 \times \frac{1}{4} + (-3) \times (-1) = 0.$$

Vì vậy vectơ $$\vec{n}$$ vuông góc với hai vectơ chỉ phương $$\overrightarrow{FH}$$ và $$\overrightarrow{FK}$$ của mặt phẳng $$(FHK)$$ và do đó $$\vec{n}$$ là vectơ pháp tuyến của mặt phẳng $$(FHK)$$.

b) Từ đó suy ra một phương trình tổng quát của mặt phẳng $$(FHK)$$ với pháp tuyến $$(4; 4; -3)$$ được cho bởi: $$4x + 4y - 3z + d = 0$$, trong đó $$d$$ là một tham số mà ta sẽ xác định. Điểm $$F(1; 0; 1)$$ thuộc mặt phẳng $$(FHK)$$ nên tọa độ của nó thỏa mãn phương trình của $$(FHK)$$. Từ đó suy ra:

$$4 \times 1 + 4 \times 0 - 3 \times 1 + d = 0 \iff 1 + d = 0 \iff d = -1.$$

Do đó một phương trình tổng quát của mặt phẳng $$(FHK)$$ là: $$4x + 4y - 3z - 1 = 0$$.

c) Vì song song với mặt phẳng $$(FHK)$$, nên mặt phẳng $$P$$ cũng nhận $$\vec{n}(4; 4; -3)$$ làm vectơ pháp tuyến và do đó một phương trình tổng quát của $$P$$ có dạng: $$4x + 4y - 3z + d' = 0$$, trong đó $$d'$$ là một tham số mà ta sẽ xác định. Mặt khác, $$P$$ đi qua trung điểm $$I$$ của đoạn thẳng $$[EF]$$, với tọa độ $$I = \left(\frac{0+1}{2}; \frac{0+0}{2}; \frac{1+1}{2}\right) = \left(\frac{1}{2}; 0; 1\right)$$ nên giá trị của $$d'$$ là nghiệm của phương trình:

$$4 \times \frac{1}{2} + 4 \times 0 - 3 \times 1 + d' = 0 \iff -1 + d' = 0 \iff d' = 1.$$

Do đó một phương trình tổng quát của mặt phẳng $$P$$ là: $$4x + 4y - 3z + 1 = 0$$.

d) Đường thẳng $$(AE)$$ đi qua điểm $$A(0; 0; 0)$$ nhận $$\overrightarrow{AE} = (0; 0; 1)$$ làm vectơ chỉ phương nên có phương trình tham số:

$$\begin{cases} x = 0 \\ y = 0 \\ z = t \end{cases} \quad (t \in \mathbb{R}).$$

Gọi $$M'(x; y; z)$$ là giao điểm của đường thẳng $$(AE)$$ và mặt phẳng $$P$$. Khi đó ta có:

$$M' \in (AE) \cap P \iff \exists t \in \mathbb{R} : \begin{cases} (x; y; z) = (0; 0; t) \\ 4x + 4y - 3z + 1 = 0 \end{cases} \iff \begin{cases} x = 0, \, y = 0 \\ -3t + 1 = 0 \end{cases} \iff t = \frac{1}{3}.$$

Vậy tọa độ giao điểm $$M'$$ cần tìm là $$\left(0; 0; \frac{1}{3}\right)$$.

2. a) Đường thẳng $$\Delta$$ đi qua điểm $$E(0; 0; 1)$$ và vuông góc với mặt phẳng $$P$$ nên nhận $$\vec{n}(4; 4; -3)$$ làm vectơ chỉ phương, do đó có một phương trình tham số được cho bởi:

$$\begin{cases} x = 4t \\ y = 4t \\ z = 1 - 3t \end{cases} \quad (t \in \mathbb{R}).$$

b) Mặt phẳng $$(ABC)$$ có phương trình $$z = 0$$. Gọi $$L(x; y; z)$$ là giao điểm của đường thẳng $$\Delta$$ và mặt phẳng $$(ABC)$$. Khi đó ta có:

$$L \in \Delta \cap (ABC) \iff \exists t \in \mathbb{R} : \begin{cases} (x; y; z) = (4t; 4t; 1 - 3t) \\ z = 0 \end{cases} \iff 1 - 3t = 0 \iff t = \frac{1}{3}.$$

Vậy tọa độ giao điểm $$L$$ cần tìm là $$\left(\frac{4}{3}; \frac{4}{3}; 0\right)$$.

c) Đường thẳng $$\Delta$$ đi qua điểm $$E(0; 0; 1)$$ và điểm $$L\left(\frac{4}{3}; \frac{4}{3}; 0\right)$$ nên để vẽ đường thẳng $$\Delta$$, ta xác định vị trí của điểm $$L$$ rồi nối thẳng $$E$$ và $$L$$.

d) Đường thẳng $$\Delta$$ có phương trình tham số $$\begin{cases} x = 4t \\ y = 4t \\ z = 1 - 3t \end{cases}$$ $$(t \in \mathbb{R})$$.

Đường thẳng $$(BF)$$ đi qua điểm $$B(1; 0; 0)$$ và nhận $$\overrightarrow{BF} = (0; 0; 1)$$ làm vectơ chỉ phương nên có phương trình tham số:

$$\begin{cases} x = 1 \\ y = 0 \\ z = t' \end{cases} \quad (t' \in \mathbb{R}).$$

Nếu $$\Delta$$ và $$(BF)$$ cắt nhau tại điểm có tọa độ $$(x; y; z)$$ thì tồn tại các số thực $$t$$ và $$t'$$ sao cho:

$$\begin{cases} 4t = 1 \\ 4t = 0 \\ 1 - 3t = t' \end{cases}$$

Từ đó suy ra $$\frac{1}{4} = 0$$ (vô lý). Do vậy $$\Delta$$ và $$(BF)$$ không cắt nhau.

Đường thẳng $$(CG)$$ đi qua điểm $$C(1; 1; 0)$$ và nhận $$\overrightarrow{CG} = (0; 0; 1)$$ làm vectơ chỉ phương nên có phương trình tham số:

$$\begin{cases} x = 1 \\ y = 1 \\ z = t'' \end{cases} \quad (t'' \in \mathbb{R}).$$

Xét hệ phương trình giao điểm của $$\Delta$$ và $$(CG)$$:

$$\begin{cases} 4t = 1 \\ 4t = 1 \\ 1 - 3t = t'' \end{cases} \iff \begin{cases} t = \frac{1}{4} \\ t'' = 1 - \frac{3}{4} = \frac{1}{4} \end{cases}.$$

Ta kết luận rằng hai đường thẳng $$\Delta$$ và $$(CG)$$ cắt nhau tại điểm có tọa độ $$\left(1; 1; \frac{1}{4}\right)$$.

---

## Bài 4 (5 điểm): Dành cho các thí sinh theo chương trình chuyên sâu

Ký hiệu $$\mathbb{Z}$$ là tập các số nguyên. Trong bài tập này, ta nghiên cứu tập hợp $$S$$ các ma trận $$A$$ có dạng $$A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$, trong đó $$a, b, c, d \in \mathbb{Z}$$ và thỏa mãn $$ad - bc = 1$$. Ta ký hiệu $$I$$ là ma trận đơn vị $$I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$$.

### Phần A: Một số ví dụ các ma trận nằm trong tập hợp $$S$$

1. Chứng minh rằng $$A = \begin{pmatrix} 6 & 5 \\ -5 & -4 \end{pmatrix}$$ nằm trong $$S$$.
2. Chứng minh rằng có đúng bốn ma trận có dạng $$\begin{pmatrix} a & 2 \\ 3 & d \end{pmatrix}$$ nằm trong $$S$$; mô tả tường minh chúng.
3. a) Giải trong $$\mathbb{Z}$$ phương trình $$(E) : 5x - 2y = 1$$. Học sinh có thể lưu ý rằng cặp $$(1; 2)$$ là một nghiệm đặc biệt của phương trình này.
   b) Chứng minh rằng có vô hạn ma trận có dạng $$A = \begin{pmatrix} a & b \\ 2 & 5 \end{pmatrix}$$ nằm trong $$S$$. Hãy mô tả chúng.

### Phần B: Một số tính chất của các ma trận nằm trong tập hợp $$S$$

Trong phần này, ta ký hiệu $$A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$ một ma trận nằm trong tập hợp $$S$$. Nhắc lại rằng $$a, b, c, d$$ là các số nguyên sao cho $$ad - bc = 1$$.

1. Chứng minh rằng các số nguyên $$a, b$$ là nguyên tố cùng nhau.
2. Xét ma trận $$B = \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$$.
   a) Tính tích $$AB$$. Ta chấp nhận mà không chứng minh rằng $$AB = BA$$.
   b) Từ đó suy ra $$A$$ là một ma trận khả nghịch và hãy tính ma trận nghịch đảo $$A^{-1}$$.
3. Giả sử $$x, y$$ là các số nguyên. Ký hiệu $$x', y'$$ là các số nguyên sao cho $$\begin{pmatrix} x' \\ y' \end{pmatrix} = A \begin{pmatrix} x \\ y \end{pmatrix}$$.
   a) Chứng minh rằng $$x = dx' - by'$$. Ta chấp nhận mà không chứng minh rằng $$y = ay' - cx'$$.
   b) Gọi $$D$$ là ước chung lớn nhất của $$x$$ và $$y$$, và $$D'$$ là ước chung lớn nhất của $$x'$$ và $$y'$$. Chứng minh rằng $$D = D'$$.
4. Xét hai dãy số tự nhiên $$(x_n)$$ và $$(y_n)$$ được xác định như sau: $$x_0 = 2019, y_0 = 673$$ và với mọi số tự nhiên $$n$$ thì

$$\begin{cases} x_{n+1} = 2x_n + 3y_n \\ y_{n+1} = x_n + 2y_n \end{cases}$$

Bằng cách sử dụng câu trên, xác định ước chung lớn nhất của $$x_n$$ và $$y_n$$.

### Lời giải

**Phần A**

1. Đối với ma trận $$A$$, ta có $$a = 6, b = 5, c = -5, d = -4$$ là các số nguyên và $$ad - bc = 6 \times (-4) - 5 \times (-5) = -24 + 25 = 1$$, nên ma trận $$A$$ nằm trong $$S$$.

2. Xét ma trận $$A = \begin{pmatrix} a & 2 \\ 3 & d \end{pmatrix} \in S$$, khi đó $$a$$ và $$d$$ là các số nguyên thỏa mãn:

$$ad - 6 = 1 \iff ad = 7 \iff (a = 1; d = 7) \text{ hoặc } (a = 7; d = 1) \text{ hoặc } (a = -1; d = -7) \text{ hoặc } (a = -7; d = -1).$$

Do đó có đúng bốn ma trận có dạng $$\begin{pmatrix} a & 2 \\ 3 & d \end{pmatrix}$$ nằm trong $$S$$:

$$\begin{pmatrix} 1 & 2 \\ 3 & 7 \end{pmatrix}, \quad \begin{pmatrix} 7 & 2 \\ 3 & 1 \end{pmatrix}, \quad \begin{pmatrix} -1 & 2 \\ 3 & -7 \end{pmatrix}, \quad \begin{pmatrix} -7 & 2 \\ 3 & -1 \end{pmatrix}.$$

3. a) Vì cặp $$(1; 2)$$ là nghiệm của phương trình $$(E)$$, nên ta có $$5 \times 1 - 2 \times 2 = 1$$, từ đó ta suy ra

$$5(x - 1) - 2(y - 2) = (5x - 2y) - (5 \times 1 - 2 \times 2) = 1 - 1 = 0.$$

Từ đó ta có $$5(x - 1) = 2(y - 2)$$. Vì $$5$$ và $$2$$ nguyên tố cùng nhau, nên theo bổ đề Gauss, ta có $$y - 2$$ chia hết cho $$5$$ và do đó có dạng $$y - 2 = 5k$$, $$k \in \mathbb{Z} \iff y = 5k + 2$$, $$k \in \mathbb{Z}$$. Thay $$y$$ lại phương trình ban đầu ta được $$x = 2k + 1$$, $$k \in \mathbb{Z}$$. Như vậy mọi nghiệm nguyên của phương trình $$5x - 2y = 1$$ được cho bởi $$(x; y) = (2k + 1; 5k + 2)$$, $$k \in \mathbb{Z}$$.

b) Xét ma trận $$A = \begin{pmatrix} a & b \\ 2 & 5 \end{pmatrix} \in S$$, khi đó $$a$$ và $$b$$ là những số nguyên thỏa mãn: $$5a - 2b = 1$$, nói cách khác $$(a; b)$$ chính là cặp nghiệm nguyên của phương trình $$(E)$$. Vì số nghiệm của $$(E)$$ là vô hạn nên có vô hạn ma trận dạng $$\begin{pmatrix} a & b \\ 2 & 5 \end{pmatrix}$$ trong $$S$$ và tất cả các ma trận đó được biểu diễn bởi: $$\begin{pmatrix} 2k + 1 & 5k + 2 \\ 2 & 5 \end{pmatrix}$$, $$k \in \mathbb{Z}$$.

**Phần B**

1. Từ đẳng thức $$ad - bc = 1$$, theo định lý Bézout ta suy ra rằng ước chung lớn nhất của hai số nguyên $$a$$ và $$b$$ là $$1$$, nghĩa là chúng nguyên tố cùng nhau.

2. a) Xét ma trận $$A = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in S$$ và $$B = \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$$. Ta có:

$$AB = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix} = \begin{pmatrix} ad - bc & 0 \\ 0 & ad - bc \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I.$$

b) Vì $$AB = BA = I$$, nên ma trận $$A$$ là khả nghịch và có ma trận nghịch đảo $$A^{-1} = B$$. Hơn nữa vì $$da - (-b)(-c) = ad - bc = 1$$, nên ma trận nghịch đảo $$B$$ của $$A$$ cũng thuộc $$S$$.

3. a) Từ $$\begin{pmatrix} x' \\ y' \end{pmatrix} = A \begin{pmatrix} x \\ y \end{pmatrix}$$ ta nhân hai vế bên trái với $$A^{-1} = B$$:

$$\begin{pmatrix} x \\ y \end{pmatrix} = A^{-1} \begin{pmatrix} x' \\ y' \end{pmatrix} = B \begin{pmatrix} x' \\ y' \end{pmatrix} = \begin{pmatrix} d & -b \\ -c & a \end{pmatrix} \begin{pmatrix} x' \\ y' \end{pmatrix} = \begin{pmatrix} dx' - by' \\ -cx' + ay' \end{pmatrix},$$

và do đó suy ra $$x = dx' - by'$$ và $$y = ay' - cx'$$.

b) Vì $$D'$$ là ước chung lớn nhất của $$x'$$ và $$y'$$, nên $$D'$$ là ước của mọi tổ hợp tuyến tính nguyên của $$x'$$ và $$y'$$ và do đó $$D'$$ là ước chung của $$x$$ và $$y$$ (vì theo ý a), $$x = dx' - by'$$ và $$y = ay' - cx'$$). Từ đó ta suy ra $$D'$$ là ước của $$D$$. Hơn nữa, từ đẳng thức $$\begin{pmatrix} x' \\ y' \end{pmatrix} = A \begin{pmatrix} x \\ y \end{pmatrix}$$ ta suy ra $$x' = ax + by$$ và $$y' = cx + dy$$. Bằng cách lập luận tương tự, ta có $$D$$ là ước của $$D'$$. Do $$D, D' > 0$$ nên $$D = D'$$.

4. Biểu diễn hệ đã cho dưới dạng ma trận như sau:

$$\begin{pmatrix} x_{n+1} \\ y_{n+1} \end{pmatrix} = \begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix} \begin{pmatrix} x_n \\ y_n \end{pmatrix}.$$

Ta có $$2 \times 2 - 1 \times 3 = 1$$ nên ma trận $$A = \begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix}$$ thuộc $$S$$. Theo kết quả của những phần trước, ước chung lớn nhất của $$x_{n+1}$$ và $$y_{n+1}$$ cũng là ước chung lớn nhất của $$x_n$$ và $$y_n$$. Bằng quy nạp, ta chứng minh được rằng với mọi số tự nhiên $$n$$, ước chung lớn nhất của $$x_n$$ và $$y_n$$ cũng chính là ước chung lớn nhất của $$x_0 = 2019$$ và $$y_0 = 673$$. Vì $$2019 = 3 \times 673$$ nên ước chung lớn nhất của hai số nguyên này là $$673$$. Ta kết luận rằng, với mọi số tự nhiên $$n$$, ước chung lớn nhất của $$x_n$$ và $$y_n$$ là $$673$$.
