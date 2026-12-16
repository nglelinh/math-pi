---
layout: pi_article
issue_slug: "tap8-so07-08"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "50–51"
lang: vi
permalink: /pi/tap8-so07-08/11-goc-toan-olympic/
---

## Lời giải các bài toán Kỳ thi Toán Harvard–MIT 2/2024 *(đăng số 4/2024)*

### OC67.

Cho $$ABCD$$ là hình vuông và $$\ell$$ là đường thẳng đi qua trung điểm của đoạn $$AB$$ và cắt đoạn $$BC$$. Cho khoảng cách từ $$A$$ và $$C$$ đến $$\ell$$ lần lượt là $$4$$ và $$7$$, hãy tính diện tích của $$ABCD$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-11-oc67.svg" alt="Hình vuông ABCD và đường thẳng ℓ đi qua trung điểm AB">
  <figcaption>Hình vẽ lời giải bài OC67.</figcaption>
</figure>

**Lời giải.** Xét đường thẳng $$\ell'$$ qua $$B$$ song song với $$\ell$$ và hạ các đường vuông góc từ $$A$$ và $$C$$ đến $$\ell'$$. Chú ý rằng vì $$\ell$$ đi qua trung điểm đoạn $$AB$$ nên khoảng cách từ $$B$$ đến $$\ell$$ bằng $$4$$. Như vậy, khoảng cách từ $$A$$ và $$C$$ đến $$\ell'$$ lần lượt là $$4 + 4 = 8$$ và $$4 + 7 = 11$$.

Gọi $$P$$ và $$Q$$ lần lượt là chân đường vuông góc từ $$A$$ và $$C$$ đến $$\ell'$$. Do $$\angle PBA + \angle QBC = 90^\circ$$, ta suy ra $$\angle PAB = \angle QBC$$. Như vậy hai tam giác vuông $$PAB$$ và $$QBC$$ bằng nhau vì có cạnh huyền và góc nhọn bằng nhau.

Ta suy ra $$BP = CQ = 11$$. Vậy độ dài cạnh của hình vuông là

$$\sqrt{AP^2 + BP^2} = \sqrt{8^2 + 11^2} = \sqrt{185}.$$

Ta có diện tích hình vuông là $$185$$.

### OC68.

Tính tổng của tất cả các số nguyên dương $$n$$ thỏa mãn $$50 \le n \le 100$$ và $$2n + 3$$ không là ước của $$2^{n!} - 1$$.

**Lời giải.** Trước tiên ta chứng minh khẳng định: nếu $$n \ge 10$$ thì $$2n + 3$$ không là ước của $$2^{n!} - 1$$ khi và chỉ khi cả $$n + 1$$ và $$2n + 3$$ đều là số nguyên tố.

Giả sử cả $$n + 1$$ và $$2n + 3$$ đều là số nguyên tố, ta cần chứng minh $$2n + 3$$ không là ước của $$2^{n!} - 1$$. Giả sử phản chứng rằng $$(2n + 3) \mid (2^{n!} - 1)$$. Theo Định lý nhỏ Fermat, $$(2n + 3) \mid (2^{2n+2} - 1)$$. Tuy nhiên, vì $$n + 1$$ là số nguyên tố nên $$\gcd(2n + 2, n!) = 2$$. Sử dụng tính chất $$\gcd(2^a - 1, 2^b - 1) = 2^{\gcd(a, b)} - 1$$, ta suy ra $$(2n + 3) \mid (2^2 - 1) = 3$$, mâu thuẫn.

Chiều ngược lại, ta có $$2n + 3$$ không là ước của $$2^{n!} - 1$$. Giả sử phản chứng rằng kết luận bài toán không đúng, ta xét hai trường hợp:

- *Trường hợp 1:* $$2n + 3$$ là hợp số thì $$\varphi(2n + 3)$$ là số chẵn và không quá $$2n$$, vì vậy $$\varphi(2n + 3) \mid n!$$. Theo định lý Euler ta suy ra điều mâu thuẫn rằng $$2n + 3$$ là ước của $$2^{n!} - 1$$.
- *Trường hợp 2:* $$2n + 3$$ là số nguyên tố nhưng $$n + 1$$ là hợp số. Khi đó $$(2n + 2) \mid n!$$, vậy $$(2n + 3) \mid (2^{n!} - 1)$$, mâu thuẫn.

Như vậy khẳng định được chứng minh.

Các số nguyên tố từ $$50$$ đến $$100$$ là $$53; 59; 61; 67; 71; 73; 79; 83; 89; 97$$. Nếu một trong số này là $$n + 1$$, thì những số thỏa mãn $$2n + 3$$ nguyên tố là $$53, 83$$ và $$89$$ (tương ứng $$2n + 3$$ bằng $$107, 167, 179$$). Vậy có $$3$$ giá trị của $$n$$ thỏa mãn đề bài: $$52, 82$$ và $$88$$. Tổng các số này là $$222$$.

### OC69.

Một con ốc sên bò trong các ô của một bảng ô vuông cỡ $$3 \times 24$$ ($$3$$ hàng và $$24$$ cột). Mỗi lần ốc sên đi từ ô hiện tại đến một ô kề bên có chung cạnh và muốn đi qua tất cả các ô của bảng, mỗi ô đúng $$1$$ lần. Giả sử ốc sên xuất phát từ ô ở hàng thứ $$2$$ cột thứ nhất, hỏi có bao nhiêu đường đi khác nhau mà ốc sên có thể đi?

**Lời giải.** Ta đánh số các hàng $$1, 2, 3$$ từ trên xuống dưới và các cột $$1, 2, \dots, 24$$ từ trái qua phải. Ta gọi ô vuông ở hàng $$i$$ cột $$j$$ là ô $$(i, j)$$.

Ở lượt đầu tiên, ốc sên không thể tiếp tục di chuyển trên hàng $$2$$ vì như vậy sẽ tạo ra hai đường cụt ở hàng $$1$$ và $$3$$. Nó có $$2$$ cách là di chuyển lên hàng $$1$$ hoặc xuống hàng $$3$$.

Tiếp tục mở rộng đường đi, ta thấy có $$2$$ cách đi trong hai cột $$2$$ và $$3$$. Như vậy với mỗi cặp $$2$$ cột tiếp theo ta có $$2$$ cách mở rộng đường đi và ở cột cuối cùng hai đầu của đường đi nối với nhau theo một cách duy nhất. Như vậy có tất cả $$2^{12} = 4096$$ đường đi khác nhau.

---

## Đề bài Cuộc thi Phần thưởng Toán học cho Nữ sinh năm 2023

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong Cuộc thi Phần thưởng Toán học cho Nữ sinh năm 2023 (*Math Prize for Girls*, do Advantage Testing Foundation / Jane Street tổ chức tại Hoa Kỳ). Các bài toán sau phù hợp với học sinh lớp $$8\text{–}10$$.

### OC76.

Giả sử có $$5000$$ tập hợp hữu hạn phân biệt mà giao của tất cả các tập này là rỗng. Tuy nhiên, giao của hai tập hợp bất kỳ trong đó là khác rỗng. Hỏi hợp của tất cả các tập này có tối thiểu bao nhiêu phần tử?

### OC77.

Tìm $$x$$ biết:

$$\begin{cases}
v - w + x - y + z = 79 \\
v + w + x + y + z = -1 \\
v + 2w + 4x + 8y + 16z = -2 \\
v + 3w + 9x + 27y + 81z = -1 \\
v + 5w + 25x + 125y + 625z = 79.
\end{cases}$$

### OC78.

Một tam giác được tạo ra một cách ngẫu nhiên như sau. Tung một cặp xúc xắc tiêu chuẩn ba lần để có được ba số ngẫu nhiên từ $$2$$ đến $$12$$, bằng cách cộng hai số xuất hiện trên mỗi cặp được tung ra. Gọi ba số này lần lượt là $$a, b$$ và $$t$$. Xét tam giác có hai cạnh có độ dài $$a$$ và $$b$$ với góc xen giữa chúng bằng $$15(t - 1)$$ độ. Hỏi xác suất để tam giác này là tam giác vuông là bao nhiêu? Viết câu trả lời của bạn dưới dạng phân số tối giản.
