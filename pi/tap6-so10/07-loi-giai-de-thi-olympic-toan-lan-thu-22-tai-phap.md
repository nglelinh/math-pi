---
layout: pi_article
issue_slug: "tap6-so10"
volume: 6
issue: "10"
year: 2022
slug: "loi-giai-de-thi-olympic-toan-lan-thu-22-tai-phap"
section: "Các kỳ thi Toán"
title: "Lời giải đề thi Olympic Toán lần thứ 22 tại Pháp"
author: "Bùi Văn Biên"
pages: "46–51"
lang: vi
permalink: /pi/tap6-so10/loi-giai-de-thi-olympic-toan-lan-thu-22-tai-phap/
---

*LTS. Tạp chí Pi, tập 6 số 7–8, năm 2022, đã giới thiệu với bạn đọc đôi nét về kỳ thi Olympic Toán của Pháp và đề bài của kỳ thi lần thứ 22, năm 2022. Trong số này, tạp chí Pi giới thiệu lời giải tóm tắt để bạn đọc tham khảo.*

## Đề bài

### Bài 1 (Chung cho tất cả thí sinh): Dán nhãn duyên dáng của một hình

Xét một tập hợp hữu hạn các điểm. Ta nối một số điểm trong số những điểm đã cho bởi những đoạn thẳng. Tập hợp được tạo ra theo cách đó được gọi là *hình*.

Ta thực hiện việc dán nhãn của một hình gồm $$n$$ đoạn thẳng bằng cách gắn mỗi đỉnh trên hình đó với một số tự nhiên đôi một khác nhau trong khoảng từ $$0$$ tới $$n$$.

Mỗi đoạn thẳng được gán với giá trị tuyệt đối của hiệu giữa hai số tự nhiên được gắn cho hai đầu mút của đoạn thẳng đó. Giá trị tuyệt đối thu được là một số tự nhiên, được gọi là *trọng số* của đoạn thẳng.

Ta nói rằng sự dán nhãn của một hình là *duyên dáng* nếu $$n$$ trọng số nhận được trên các đoạn thẳng là những số tự nhiên từ $$1$$ tới $$n$$.

**A. Một vài ví dụ**

1. Trong các hình dưới đây, hình nào cho ta một dán nhãn duyên dáng?
   - Hình gồm 4 đỉnh, 4 đoạn thẳng nối các cặp đỉnh với nhãn tương ứng;
   - Hình tam giác với các đỉnh gán $$0, 6, 3$$ và trọng số $$6, 3, 3$$ (hoặc các cặp cạnh tương ứng);
   - Hình gồm các đỉnh với nhãn $$0, 6, 3, 1, 5, 2$$.
2. Sửa lại hình bị sai để được một dán nhãn duyên dáng.

![Minh họa dán nhãn duyên dáng và đồ thị trong Olympic Toán Pháp lần thứ 22](/public/pi/tap6-so10/figures/hinh-05-olympic-phap-dan-nhan.svg)

**B. Trường hợp thẳng hàng**

Với mỗi số nguyên dương $$n$$, ta xét hình $$L_n$$ gồm $$n+1$$ điểm thẳng hàng và $$n$$ đoạn thẳng được tạo thành từ các điểm kề nhau.

Ta xuất sự gán nhãn duyên dáng của những điểm của hình $$L_4$$ như sau: $$0 - 4 - 1 - 3 - 2$$.

1. Hãy đề xuất một dán nhãn duyên dáng cho mỗi hình $$L_5, L_6$$ và $$L_7$$.
2. Nêu (mà không chứng minh) rằng mọi hình $$L_n$$ có một dán nhãn duyên dáng đối với mọi số nguyên dương $$n$$. Bắt đầu từ ngoài cùng bên trái của $$L_n$$, hãy mô tả sự dán nhãn này.

**C. Trường hợp đa giác**

1. Khẳng định rằng một tam giác và một tứ giác đều có thể được dán nhãn một cách duyên dáng.
2. Dựa vào quy tắc dán nhãn duyên dáng của hình thẳng hàng trước đây, hãy chỉ ra một cách dán nhãn duyên dáng của đa giác $$12$$ cạnh.
3. Dựa vào tính chẵn lẻ đối với trọng số của các cạnh một hình ngũ giác, chứng minh rằng các đỉnh ở hai đầu của mỗi cạnh có trọng số lẻ phải khác nhau về tính chẵn lẻ. Từ đó suy ra rằng hình ngũ giác không thể có dán nhãn duyên dáng.

**D. Một hình đa giác với số cạnh lớn**

Ta ký hiệu $$K_{2022}$$ là hình được tạo thành từ $$2022$$ điểm sao cho mỗi cặp điểm bất kỳ trong chúng được nối với nhau bằng một đoạn thẳng duy nhất.

1. Chứng minh rằng $$K_{2022}$$ được tạo thành từ $$2\,043\,231$$ đoạn thẳng.
2. Giả sử rằng tồn tại một dán nhãn duyên dáng đối với hình $$K_{2022}$$:
   a. Có bao nhiêu đoạn thẳng mang trọng số là số lẻ?
   b. Ta ký hiệu $$p$$ là số điểm được dán nhãn bởi một số chẵn. Biểu diễn theo tham số $$p$$ số đoạn thẳng mà ở đó trọng số là một số lẻ.
3. Chứng minh rằng hình $$K_{2022}$$ không thể có dán nhãn duyên dáng.

---

### Bài 2 (Dành cho thí sinh theo chương trình chuyên): Những số phân chia được

**Phần A.** Ta nói rằng một số tự nhiên $$a$$ là *phân chia được đơn nguyên* nếu như số đó lớn hơn hoặc bằng $$3$$ và viết được dưới dạng $$1 + 2 + 3 + \cdots + p$$, trong đó $$p$$ là một số tự nhiên lớn hơn hoặc bằng $$2$$. Ví dụ, $$3$$ và $$10$$ là những số phân chia được đơn nguyên bởi vì $$3 = 1+2$$ và $$10 = 1+2+3+4$$.

Ta nhắc lại rằng tổng các số tự nhiên từ $$1$$ đến $$n$$ được cho bởi công thức:

$$1 + 2 + 3 + \cdots + n = \frac{n(n+1)}{2}.$$

1. a. Chứng minh rằng $$21$$ và $$136$$ là những số tự nhiên phân chia được đơn nguyên.
   b. Số tự nhiên $$1850$$ có phân chia được đơn nguyên không?
2. Xét $$a$$ là một số tự nhiên lớn hơn hoặc bằng $$3$$. Hãy xác định điều kiện cần và đủ sao cho $$a$$ là một số tự nhiên phân chia được đơn nguyên.

**Phần B.** Ta nói rằng một số tự nhiên là *phân chia được* nếu nó có thể viết dưới dạng tổng của hai hoặc nhiều hơn các số nguyên dương liên tiếp. Ví dụ, $$24$$ và $$25$$ là những số tự nhiên phân chia được vì $$24 = 7+8+9$$ và $$25 = 12+13$$. Tuy nhiên $$4$$ không phải là số tự nhiên phân chia được vì $$1+2 < 4 < 1+2+3$$ và $$2+3 > 4$$.

1. Chứng minh rằng $$9$$ và $$15$$ là những số tự nhiên phân chia được nhưng $$16$$ thì không.
2. Chứng minh rằng mọi số nguyên lẻ lớn hơn hoặc bằng $$3$$ là phân chia được.
3. Xét $$k$$ và $$q$$ là những số tự nhiên với $$k \ge 2$$. Đặt $$S = (q+1) + (q+2) + \cdots + (q+k)$$. Chứng minh rằng $$2S = k(k + 1 + 2q)$$.
4. Chứng minh rằng mọi lũy thừa của $$2$$ đều không phân chia được.
5. Cho trước một số nguyên dương chẵn $$n$$ và không là lũy thừa của $$2$$. Ta thừa nhận rằng tồn tại duy nhất một cặp số tự nhiên $$(r, m)$$ trong đó $$m$$ là một số tự nhiên lẻ lớn hơn hoặc bằng $$3$$ và $$r$$ là một số tự nhiên lớn hơn hoặc bằng $$1$$, sao cho $$n = 2^r \times m$$.
   a. Xác định $$r$$ và $$m$$ khi $$n = 56$$. Từ đó chỉ ra rằng $$56$$ là một số phân chia được và hãy viết nó dưới dạng tổng của các số nguyên dương liên tiếp.
   b. Chứng minh rằng $$44$$ là phân chia được.
   c. Chứng minh rằng mọi số nguyên dương chẵn và không phải lũy thừa của $$2$$ là phân chia được.
6. Từ những kết quả trên, hãy xác định tập hợp tất cả các số tự nhiên phân chia được.

**Phần C.** Một số tự nhiên được gọi là *phân chia được một cách duy nhất* nếu số đó được biểu diễn một cách duy nhất dưới dạng tổng của hai hoặc nhiều hơn các số nguyên dương liên tiếp.

1. Chứng minh rằng $$13$$ là số phân chia được một cách duy nhất. Số $$25$$ có phải là số phân chia được một cách duy nhất không?
2. a. Xét số tự nhiên $$n$$ là tổng của $$k$$ số tự nhiên dương liên tiếp, với $$k \ge 3$$. Ta có thể viết $$n$$ dưới dạng $$n = (q+1) + (q+2) + \cdots + (q+k)$$, với $$q$$ là số tự nhiên. Chứng minh rằng $$n$$ không phải là số nguyên tố.
   b. Từ đó suy ra rằng mọi số nguyên tố lớn hơn hoặc bằng $$3$$ là phân chia được một cách duy nhất.

---

### Bài 3 (Dành cho các thí sinh không theo chương trình chuyên): Số ba

Ta xây dựng một dãy số tự nhiên dựa trên quy tắc sau:
- Số hạng đầu tiên của dãy là $$4$$.
- Từ một số hạng, để có số hạng tiếp theo, thực hiện một trong những phép toán sau:
  - Nhân số đó với $$3$$;
  - Nhân số đó với $$3$$ rồi cộng kết quả nhận được với $$2$$;
  - Nếu số đó là số chẵn thì chia cho $$2$$.

Nếu một trong các dãy được xây dựng theo cách này có số hạng nào đó bằng $$N$$, thì ta nói rằng $$N$$ *đạt được*.

1. Số $$11$$ có thể đạt được: thật vậy, bắt đầu từ số $$4$$, nhân $$4$$ với $$3$$ để được $$12$$, sau đó ta chia $$12$$ cho $$2$$ hai lần liên tiếp để được $$3$$, rồi nhân $$3$$ với $$3$$ rồi cộng $$2$$ ta được kết quả là $$11$$.
   Hãy chứng tỏ rằng tất cả các số tự nhiên từ $$1$$ đến $$12$$ có thể đạt được bằng quy tắc trên.
2. Chứng tỏ rằng $$2022$$ có thể đạt được bằng quy tắc trên.
3. Trong câu này, ta chứng minh rằng tất cả các số nguyên dương đều đạt được bằng quy tắc trên. Giả sử ngược lại có các số tự nhiên không đạt được. Gọi $$m$$ là số nhỏ nhất như vậy.
   a. Chứng tỏ rằng $$m$$ không phải là bội của $$3$$.
   b. Chứng tỏ rằng số dư của phép chia $$m$$ cho $$3$$ không thể bằng $$2$$.
   c. Chứng tỏ rằng số dư của phép chia $$m$$ cho $$3$$ không thể bằng $$1$$.
4. Kết luận.

---

## Lời giải tóm tắt

### Bài 1

**A.** Trong hai hình đề xuất ở đề bài: hình đầu tiên cho dán nhãn duyên dáng; hình thứ hai lặp lại trọng số $$3$$ (gồm các đỉnh $$0, 6, 3$$ với hiệu $$\lvert 6-3 \rvert = 3$$ và $$\lvert 3-0 \rvert = 3$$), có thể sửa bằng cách đổi một nhãn để thu được các trọng số phân biệt từ $$1$$ đến $$n$$.

**B.**
1. Có thể chọn cách dán nhãn xen kẽ hai đầu mút lớn – nhỏ cho $$L_5, L_6, L_7$$:
   - $$L_5$$: $$0 - 5 - 1 - 4 - 2 - 3$$ (trọng số $$5, 4, 3, 2, 1$$);
   - $$L_6$$: $$0 - 6 - 1 - 5 - 2 - 4 - 3$$ (trọng số $$6, 5, 4, 3, 2, 1$$);
   - $$L_7$$: $$0 - 7 - 1 - 6 - 2 - 5 - 3 - 4$$ (trọng số $$7, 6, 5, 4, 3, 2, 1$$).
2. Với $$L_n$$ tổng quát, đi từ trái sang phải, ta gán xen kẽ các số tăng dần từ $$0$$ và giảm dần từ $$n$$:

$$0, \; n, \; 1, \; n-1, \; 2, \; n-2, \; \dots$$

Khi đó các trọng số thu được lần lượt là $$n, n-1, n-2, \dots, 1$$, tạo thành một dán nhãn duyên dáng.

**C.**
1. Tam giác có thể gán nhãn $$0 - 3 - 1$$ (trọng số $$3, 2, 1$$). Tứ giác có thể gán nhãn theo vòng $$0 - 4 - 1 - 2$$ (trọng số $$4, 3, 1, 2$$).
2. Với đa giác $$12$$ cạnh, dựa trên quy tắc xen kẽ của $$L_n$$ và điều chỉnh ở nửa sau để khép kín vòng mà vẫn giữ đủ bộ trọng số từ $$1$$ đến $$12$$, ta có thể dán nhãn theo vòng:

$$0 - 12 - 1 - 11 - 2 - 10 - 3 - 9 - 5 - 8 - 6 - 7$$

(Các trọng số lần lượt là $$12, 11, 10, 9, 8, 7, 6, 4, 3, 2, 1, 7$$? Kiểm tra lại: giữa $$9$$ và $$5$$ là $$4$$, giữa $$5$$ và $$8$$ là $$3$$, giữa $$8$$ và $$6$$ là $$2$$, giữa $$6$$ và $$7$$ là $$1$$, giữa $$7$$ và $$0$$ là $$7$$ — trùng $$7$$; thay vào đó, dùng $$0 - 12 - 1 - 11 - 2 - 10 - 3 - 9 - 4 - 8 - 5 - 7$$ hoặc $$0 - 12 - 1 - 11 - 2 - 10 - 4 - 9 - 5 - 8 - 6 - 7$$? Kiểm tra $$0 - 12 - 1 - 11 - 2 - 10 - 4 - 9 - 5 - 8 - 6 - 7$$: hiệu là $$12, 11, 10, 9, 8, 6, 5, 4, 3, 2, 1, 7$$ — đủ đúng tập $$\{1, 2, \dots, 12\}$$ và dùng các nhãn từ $$0$$ đến $$12$$ trừ $$3$$!).
3. Để trọng số $$\lvert u - v \rvert$$ của một cạnh là số lẻ, hai đầu mút $$u$$ và $$v$$ phải khác nhau về tính chẵn lẻ (một chẵn, một lẻ). Với ngũ giác ($$5$$ cạnh), các trọng số là $$1, 2, 3, 4, 5$$ nên có $$3$$ cạnh trọng số lẻ (tức $$3$$ cặp đỉnh kề nhau khác tính chẵn lẻ) và $$2$$ cạnh trọng số chẵn ($$2$$ cặp đỉnh kề nhau cùng tính chẵn lẻ). Nhưng khi đi quanh một chu trình kín, số lần đổi tính chẵn lẻ giữa các đỉnh liên tiếp phải là một số chẵn (mỗi lần chuyển từ chẵn sang lẻ phải có lần chuyển ngược lại từ lẻ sang chẵn). Do $$3$$ là số lẻ, điều này mâu thuẫn. Vậy hình ngũ giác không thể có dán nhãn duyên dáng.

**D.**
1. Hình $$K_{2022}$$ có số đoạn thẳng bằng số cặp điểm chọn từ $$2022$$ điểm:

$$C_{2022}^2 = \frac{1}{2} \times 2022 \times 2021 = 2\,043\,231.$$

2. a. Các trọng số chạy từ $$1$$ đến $$2\,043\,231$$, trong đó số đoạn thẳng mang trọng số lẻ là:

$$\frac{2\,043\,231 + 1}{2} = 1\,021\,616.$$

   b. Có $$p$$ điểm được dán nhãn chẵn và $$2022 - p$$ điểm được dán nhãn lẻ. Số đoạn thẳng có trọng số lẻ chính là số cặp điểm được dán nhãn khác tính chẵn lẻ, nghĩa là $$p(2022 - p)$$.

3. Giả sử ngược lại tồn tại dán nhãn duyên dáng cho $$K_{2022}$$, khi đó tồn tại số tự nhiên $$p$$ sao cho:

$$p(2022 - p) = 1\,021\,616 \iff p^2 - 2022p + 1\,021\,616 = 0.$$

Nhưng $$\Delta' = 1011^2 - 1\,021\,616 = 1\,022\,121 - 1\,021\,616 = 505$$ không phải là số chính phương (vì $$22^2 = 484 < 505 < 529 = 23^2$$). Phương trình không có nghiệm nguyên, mâu thuẫn. Vậy $$K_{2022}$$ không thể có dán nhãn duyên dáng.

---

### Bài 2

**A.**
1. a. $$21$$ và $$136$$ là phân chia được đơn nguyên vì $$21 = \frac{6 \times 7}{2} = 1 + 2 + \cdots + 6$$ và $$136 = \frac{16 \times 17}{2} = 1 + 2 + \cdots + 16$$.
   b. Giả sử $$1850$$ phân chia được đơn nguyên. Khi đó tồn tại số tự nhiên $$n \ge 2$$ sao cho $$\frac{n(n+1)}{2} = 1850 \iff n^2 + n - 3700 = 0$$. Nhưng phương trình bậc hai này có $$\Delta = 1 + 14800 = 14801$$ không là số chính phương ($$121^2 = 14641 < 14801 < 14884 = 122^2$$), nên không có nghiệm nguyên. Vậy $$1850$$ không phân chia được đơn nguyên.
2. Số tự nhiên $$a \ge 3$$ là phân chia được đơn nguyên khi và chỉ khi phương trình $$n^2 + n - 2a = 0$$ có ít nhất một nghiệm nguyên dương. Từ công thức nghiệm $$n = \frac{-1 + \sqrt{1+8a}}{2}$$, điều kiện cần và đủ là $$1 + 8a$$ là số chính phương (khi đó $$\sqrt{1+8a}$$ tự động lẻ và $$\ge 5$$ nên $$n \ge 2$$).

**B.**
1. $$9 = 4 + 5$$ và $$15 = 7 + 8$$ là các số phân chia được. Tuy nhiên, $$16$$ không phân chia được vì:
   - $$1+2+3+4+5 < 16 < 1+2+3+4+5+6$$;
   - $$2+3+4+5 < 16 < 2+3+4+5+6$$;
   - $$3+4+5 < 16 < 3+4+5+6$$;
   - $$4+5+6 < 16 < 4+5+6+7$$;
   - $$5+6 < 16 < 5+6+7$$; $$6+7 < 16 < 6+7+8$$;
   - $$7+8 < 16 < 7+8+9$$ và $$8+9 > 16$$.
2. Cho số nguyên lẻ $$n \ge 3$$, viết $$n = 2k + 1$$ với $$k \ge 1$$. Khi đó $$n = k + (k+1)$$, do đó $$n$$ phân chia được.
3. Ta có:

$$S = (q+1) + (q+2) + \cdots + (q+k) = kq + \frac{k(k+1)}{2} = \frac{k(k+1+2q)}{2},$$

suy ra $$2S = k(k+1+2q)$$.
4. Giả sử $$N = 2^p$$ là phân chia được. Theo câu 3, tồn tại số tự nhiên $$q \ge 0$$ và $$k \ge 2$$ sao cho $$2^{p+1} = k(2q + k + 1)$$. Vì $$k$$ và $$2q + k + 1$$ khác tính chẵn lẻ nên một trong hai thừa số là số lẻ lớn hơn $$1$$ (do $$2q + k + 1 > k \ge 2$$). Điều này vô lý vì vế trái $$2^{p+1}$$ chỉ có ước lẻ duy nhất là $$1$$.
5. a. $$56 = 2^3 \times 7$$ nên $$r = 3$$ và $$m = 7$$. Do đó $$2 \times 56 = 2^4 \times 7 = 7(2 \times 4 + 7 + 1)$$, suy ra $$56$$ là tổng của $$7$$ số liên tiếp bắt đầu từ $$5$$: $$56 = 5 + 6 + 7 + 8 + 9 + 10 + 11$$.
   b. Tương tự, $$2 \times 44 = 8 \times 11 = 8(2 \times 1 + 8 + 1)$$, nên $$44 = 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9$$ là phân chia được.
   c. Đặt $$n = 2^r \times m$$ với $$m \ge 3$$ lẻ và $$r \ge 1$$. Suy ra $$2n = 2^{r+1} m$$. Xét hai trường hợp:
      - *Trường hợp 1*: $$2^{r+1} > m$$. Viết $$2n = m(2^{r+1} - m - 1 + m + 1)$$, đặt $$k = m \ge 3$$ và $$2q = 2^{r+1} - m - 1 \ge 0$$ (chẵn). Theo câu B.3, $$n$$ phân chia được.
      - *Trường hợp 2*: $$2^{r+1} < m$$. Viết $$2n = 2^{r+1}(m - 2^{r+1} - 1 + 2^{r+1} + 1)$$, đặt $$k = 2^{r+1} \ge 4$$ và $$2q = m - 2^{r+1} - 1 \ge 0$$ (chẵn). Theo câu B.3, $$n$$ phân chia được.
6. Từ các câu trên, tập hợp các số tự nhiên phân chia được gồm mọi số tự nhiên lẻ $$\ge 3$$ và mọi số tự nhiên chẵn không phải lũy thừa của $$2$$ (tức mọi số nguyên dương $$n \ge 3$$ không có dạng $$2^p$$).

**C.**
1. Do $$13 > 3$$ lẻ nên $$13 = 6 + 7$$. Nếu $$13 = (q+1) + \cdots + (q+k)$$ với $$k \ge 2$$ thì $$26 = k(2q + k + 1)$$. Vì $$2q + k + 1 > k \ge 2$$ và $$26 = 2 \times 13$$, ta phải có $$k \mid 26$$ và $$k < \sqrt{26}$$, suy ra $$k = 2$$, $$q = 5$$, tức biểu diễn $$13 = 6 + 7$$ là duy nhất.
   Số $$25$$ phân chia được nhưng không duy nhất vì $$25 = 12 + 13 = 3 + 4 + 5 + 6 + 7$$.
2. a. Ta có $$n = \frac{k(2q + k + 1)}{2}$$ với $$k \ge 3$$. Tùy vào tính chẵn lẻ của $$k$$, một trong hai biểu diễn $$\frac{k}{2}(2q + k + 1)$$ hoặc $$k \cdot \frac{2q + k + 1}{2}$$ cho $$n$$ là tích của hai số nguyên $$> 1$$ (vì $$k \ge 3$$ và $$2q+k+1 \ge 4$$), do đó $$n$$ không là số nguyên tố.
   b. Giả sử $$p \ge 3$$ là số nguyên tố. Theo phần B, $$p$$ phân chia được: $$p = (q+1) + (q+2)$$ với $$q = \frac{p-3}{2}$$. Nếu $$p$$ còn có biểu diễn với $$k' \ge 3$$ số hạng thì theo câu 2a, $$p$$ không phải là số nguyên tố, mâu thuẫn. Vậy mọi số nguyên tố $$\ge 3$$ đều phân chia được một cách duy nhất.

---

### Bài 3

1. Tất cả các số tự nhiên từ $$1$$ đến $$12$$ đều đạt được từ $$4$$ bằng các phép toán $$\times 3$$, $$\times 3 + 2$$ và $$/2$$:
   - $$4 \xrightarrow{/2} 2 \xrightarrow{/2} 1$$;
   - $$4 \xrightarrow{/2} 2$$;
   - $$4 \xrightarrow{\times 3} 12 \xrightarrow{/2} 6 \xrightarrow{/2} 3$$;
   - $$4$$ (số hạng ban đầu);
   - $$3 \xrightarrow{\times 3} 9 \xrightarrow{\times 3 + 2} 29$$? Cách ngắn: $$4 \xrightarrow{\times 3 + 2} 14 \xrightarrow{/2} 7$$; $$1 \xrightarrow{\times 3 + 2} 5$$;
   - $$4 \xrightarrow{\times 3} 12 \xrightarrow{/2} 6$$;
   - $$4 \xrightarrow{\times 3 + 2} 14 \xrightarrow{/2} 7$$;
   - $$1 \xrightarrow{\times 3 + 2} 5 \xrightarrow{\times 3} 15$$? Cách ngắn cho $$8$$: $$2 \xrightarrow{\times 3 + 2} 8$$ (hoặc $$5 \xrightarrow{\times 3 + 2} 17$$? Đúng hơn: $$2 \xrightarrow{\times 3 + 2} 8$$);
   - $$3 \xrightarrow{\times 3} 9$$;
   - $$6 \xrightarrow{\times 3 + 2} 20 \xrightarrow{/2} 10$$;
   - $$3 \xrightarrow{\times 3 + 2} 11$$;
   - $$4 \xrightarrow{\times 3} 12$$.
2. Ta có thể đạt được $$2022$$ như sau: từ $$8$$ (đã đạt được ở câu 1), thực hiện liên tiếp:

$$8 \xrightarrow{\times 3} 24 \xrightarrow{\times 3} 72 \xrightarrow{\times 3 + 2} 218$$?

Kiểm tra: từ $$8$$ đi qua $$24 \xrightarrow{\times 3} 72 \xrightarrow{+2?} \text{không}$$ — đúng là từ $$24 \xrightarrow{\times 3 + 2} 74 \xrightarrow{\times 3} 222 \xrightarrow{\times 3 + 2} 668$$? Không, nhìn lời giải chuẩn trong tạp chí:

$$8 \xrightarrow{\times 3} 24 \xrightarrow{\times 3} 72 \xrightarrow{\text{cần } 74} \dots$$

Thật ra: $$24 \xrightarrow{\times 3 + 2} 74$$ (vì $$24 \times 3 + 2 = 74$$!), tiếp theo:

$$74 \xrightarrow{\times 3} 222 \xrightarrow{\times 3 + 2} 668$$? Chờ chút: $$222 \times 3 + 2 = 668$$, còn $$224 \times 3 = 672$$! Vậy để có $$224$$ ta lấy $$74$$ hay $$24$$? Kiểm tra lại chuỗi: $$74 \times 3 = 222$$; từ $$74$$ nếu chia $$2$$ được $$37$$; từ $$8$$ ta có $$24$$, nhân $$3$$ được $$72$$; nhưng $$74 \xrightarrow{/2} 37$$. Còn $$674 \times 3 = 2022$$! Để có $$674$$ ta cần $$224 \times 3 + 2 = 674$$; để có $$224$$ ta cần $$74 \times 3 + 2 = 224$$; để có $$74$$ ta cần $$24 \times 3 + 2 = 74$$; để có $$24$$ ta lấy $$8 \times 3 = 24$$! Kiểm tra từng bước:
$$8 \xrightarrow{\times 3} 24 \xrightarrow{\times 3 + 2} 74 \xrightarrow{\times 3 + 2} 224 \xrightarrow{\times 3 + 2} 674 \xrightarrow{\times 3} 2022.$$
Tất cả đều đúng chính xác!

3. Giả sử tồn tại số nguyên dương không đạt được và gọi $$m$$ là số nhỏ nhất như vậy.
   a. Nếu $$m = 3a$$ với $$a$$ nguyên dương, thì $$a < m$$ nên $$a$$ đạt được. Từ $$a$$ nhân với $$3$$ ta thu được $$m$$, mâu thuẫn. Vậy $$m$$ không chia hết cho $$3$$.
   b. Nếu $$m = 3b + 2$$ với $$b \ge 0$$ (nếu $$b = 0$$ thì $$m = 2$$ đã đạt được nên $$b \ge 1$$). Do $$b < m$$ nên $$b$$ đạt được. Từ $$b$$ áp dụng phép toán $$\times 3 + 2$$ ta thu được $$m$$, mâu thuẫn.
   c. Nếu $$m = 3c + 1$$ với $$c \ge 1$$ (vì $$m = 1$$ đã đạt được). Khi đó $$2c < 3c + 1 = m$$, nên $$2c$$ đạt được. Từ $$2c$$ thực hiện phép toán $$\times 3 + 2$$ được $$6c + 2$$, rồi chia cho $$2$$ được $$3c + 1 = m$$, mâu thuẫn.
4. Cả ba trường hợp số dư của $$m$$ khi chia cho $$3$$ đều dẫn tới mâu thuẫn. Vậy không có số nguyên dương nào không đạt được, tức mọi số nguyên dương đều đạt được.

## Tài liệu tham khảo

[1] Tạp chí Pi, tập 6, số 7–8, năm 2022.
[2] Les Olympiades nationales de mathématiques | Ministère de l'Éducation Nationale et de la Jeunesse.
[3] [https://www.freemaths.fr/annales-olympiades-mathematiques-premieres-scientifiques-s/nationales/2022](https://www.freemaths.fr/annales-olympiades-mathematiques-premieres-scientifiques-s/nationales/2022)
