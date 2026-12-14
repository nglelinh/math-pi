---
layout: pi_article
issue_slug: "tap3-so05"
volume: 3
issue: 5
year: 2019
slug: "ve-bai-toan-p268"
section: "Học cùng Pi"
title: "Về bài toán P268"
author: "Phùng Hồ Hải"
pages: "37–39"
lang: vi
permalink: /pi/tap3-so05/ve-bai-toan-p268/
---

*Phùng Hồ Hải*

Đề bài và lời giải của bài P268 đã được đăng tải trong Mục Giải bài kì trước, thuộc Chuyên mục Thách thức toán học, của số Tạp chí này (xem trang 26).

Trong bài viết này, tôi xin trao đổi những suy nghĩ của mình xung quanh câu hỏi “Phải chăng, để giải được bài P268, cần có một linh cảm toán học đặc biệt hoặc cần một sự may mắn đặc biệt?”, hay nói một cách khác, “Phải chăng bài đã ra là một bài toán mang tính đánh đố?”.

## 1

Lời giải đã được đăng tải trong số Tạp chí này khiến cho những người không dành nhiều thời gian suy nghĩ về bài P268 có thể có ấn tượng, đây là một bài toán đặt ngược, hay là bài toán “may mắn”, nghĩa là, từ ví dụ dãy $$a_n = v_2(n), n \in \mathbb{N}^*$$ mà người ta đặt ra bài toán này.

Tuy nhiên, đứng về mặt logic, việc đặt ra câu hỏi tồn tại hay không một dãy không tuần hoàn nhưng mỗi số hạng trong dãy đó đều lặp lại theo một chu kỳ nào đó của riêng mình là hoàn toàn hợp lý.

Chúng ta hãy cùng suy nghĩ xem có thể tìm ra lời giải cho bài P268 bằng cách nào. Trước tiên, đối với một câu hỏi không xác định tính đúng sai (tồn tại hay không tồn tại), sẽ có hai cách tiếp cận hiển nhiên.

*Cách thứ nhất:* tìm cách chứng minh sự không tồn tại – bằng cách rút ra các tính chất mâu thuẫn nhau của dãy số, từ giả thiết về sự tồn tại dãy số. Chẳng hạn, ta có thể cố gắng suy ra sự tuần hoàn của một dãy số, có tính chất “mỗi số hạng đều lặp lại theo một chu kỳ nào đó của riêng mình”. Quá trình này nếu không thành công có thể dẫn ta đến phỏng đoán rằng, dãy thỏa mãn điều kiện đầu bài thực ra là tồn tại.

*Cách thứ hai*, ngược lại: chứng minh sự tồn tại của dãy thỏa mãn điều kiện đầu bài, chẳng hạn bằng cách xây dựng cụ thể một dãy như thế. Với cách tiếp cận này, trong chính quá trình xây dựng dãy, ta cũng có thể rút ra được kết luận, hoặc phỏng đoán, là dãy thỏa mãn điều kiện bài toán thực ra không tồn tại.

Tóm lại, dù tiếp cận với phương pháp nào ta cũng không thể cứng nhắc xác định với mình “điều phải chứng minh” – vì rõ ràng ta chưa xác định được điều phải chứng minh.

## 2

Mặc dù đây có thể không phải là cách suy nghĩ truyền thống của các bạn học sinh, nhưng chúng ta sẽ bắt đầu với cách thứ hai: thử xây dựng một dãy số thỏa mãn điều kiện của bài toán. Nếu trong quá trình xây dựng gặp khó khăn thì những khó khăn đó có thể là một gợi ý cho chúng ta về một chứng minh sự không tồn tại của dãy số thỏa mãn điều kiện đầu bài.

Ta sẽ coi việc xây dựng dãy số như là việc điền dần dần các số vào một dãy các ô trống trong bảng như dưới đây, mà ở dòng thứ nhất ghi số thứ tự các số hạng của dãy số:

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | |

Rõ ràng, bài toán chỉ quan tâm tới tính tuần hoàn của dãy số, nghĩa là, việc các số có giống nhau hay không, còn giá trị cụ thể của chúng bằng bao nhiêu không quan trọng. Vì thế, đối với số đầu tiên ta sẽ điền số 0 cho đơn giản (trong thực tế, ta có thể điền số bất kỳ). Theo giả thiết thì số 0 sẽ lặp lại. Tất nhiên nó không thể lặp lại theo chu kỳ 1. Vậy nó sẽ lặp lại theo chu kỳ nào? Không biết điều đó, ta sẽ thử với giá trị đơn giản nhất có thể, 2, và có bảng:

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | | 0 | | 0 | | 0 | | 0 | | 0 | | 0 | | 0 | |

Số thứ hai có thể nhận giá trị bất kỳ khác 0, vậy để đơn giản, ta chọn nó bằng 1. Chu kỳ lặp lại của số này bằng bao nhiêu? Không thể bằng 2, vì khi đó dãy sẽ tuần hoàn. Và cũng không thể bằng 3 hay một số lẻ nào khác.[^1] Vậy ta sẽ chọn số nhỏ nhất như thế, đó là 4. Ta có:

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 0 | | 0 | 1 | 0 | | 0 | 1 | 0 | | 0 | 1 | 0 | |

Đến đây, các ô còn lại là $$4, 8, 12, 16, \dots$$; tức là, tất cả các ô tương ứng với các số chia hết cho 4. Ta có thể tiếp tục với suy luận ở trên, chọn một giá trị nào đó cho số hạng thứ 4, ví dụ 2. Tất nhiên số hạng này không thể lặp lại với chu kỳ 4, và ta sẽ cho nó lặp lại với chu kỳ 8, v.v.

Bảng nhận được chính là dãy số $$a_n = v_2(n), n \in \mathbb{N}^*$$! Tuy nhiên, có thể thấy rằng đây chỉ là một sự tình cờ. Trong thực tế, có vô vàn dãy số thỏa mãn điều kiện bài toán.

## 3

Ta hãy thử suy nghĩ theo hướng (mà nhiều bài toán có dạng gần tương tự đều kết luận) rằng, dãy thỏa mãn điều kiện bài toán thực ra không tồn tại. Vậy điều gì cản trở nó?

Trong bài toán có đề cập hai tính chất:

a) Dãy tuần hoàn;
b) Mỗi số hạng lặp lại vô hạn lần theo một chu kỳ nào đó của riêng mình.

Tất nhiên, a) suy ra b). Vậy câu trả lời phủ định đối với câu hỏi của bài toán cũng có nghĩa là “b) cũng suy ra a)”. Cụ thể “mọi dãy thỏa mãn điều kiện b) sẽ là dãy tuần hoàn”.

Như có thể nhìn thấy từ những thảo luận bên trên, bản chất của yêu cầu b) là phân chia tập chỉ số (nghĩa là tập các số nguyên dương) thành các cấp số cộng (để từ đó, ứng với các số hạng có chỉ số là các số hạng trong mỗi cấp số cộng, ta xác định một giá trị nào đó, chỉ phụ thuộc vào cấp số cộng đó). Tất nhiên, để tránh mâu thuẫn khi xác định các giá trị, các cấp số cộng đó không nên “giao nhau” – nghĩa là, không nên cùng chứa một số nguyên dương nào đó. Vậy khi nào các cấp số cộng có thể giao nhau? Câu trả lời cho câu hỏi này dành cho bạn đọc, như một bài tập:

**Bài toán 1.** Chứng minh rằng, hai cấp số cộng $$(a_0 + kd)_{k \in \mathbb{N}}$$ và $$(a_0' + k'd')_{k' \in \mathbb{N}}$$, $$d, d' \in \mathbb{N}^*$$, cùng chứa một số tự nhiên khi và chỉ khi $$(a_0 - a_0') \vdots (d, d')$$.[^2]

Như vậy, nếu hai cấp số cộng có các công sai nguyên tố cùng nhau thì chắc chắn chúng sẽ giao nhau. Nhận xét này cũng gợi ý cho chúng ta xây dựng các cấp số cộng mà công sai “rất không nguyên tố cùng nhau” – chẳng hạn, chúng đôi một chia hết cho nhau. Điều này gợi ý cho chúng ta xây dựng dãy với tập chỉ số của các số hạng lặp là các cấp số cộng với công sai là $$2, 4, 8, \dots$$

Ngoài ra, cũng theo hướng suy nghĩ của mục 3 ở trên, ta có nhận xét rằng không thể chỉ chia tập chỉ số (tức là tập $$\mathbb{N}^*$$) thành hữu hạn cấp số cộng được. Vì khi đó dãy số nhận được sẽ tuần hoàn. Việc chứng minh lại dành cho bạn đọc. Cụ thể, xin mời bạn đọc giải bài toán sau:

**Bài toán 2.** Cho một dãy $$(a_n)$$ có tính chất: với mọi chỉ số $$n$$, tồn tại một cấp số cộng $$A_n \subset \mathbb{N}^*$$ sao cho $$n \in A_n$$ và mọi số hạng của dãy với chỉ số nằm trong $$A_n$$ đều bằng nhau. Giả sử rằng, chỉ cần có hữu hạn cấp số cộng $$A_n$$ như vậy. Chứng minh rằng, dãy $$(a_n)$$ là dãy tuần hoàn.

Chúng ta thấy rằng lời giải của các bài toán 2 và 3 liên quan đến vấn đề đồng dư. Cụ thể, một cấp số cộng với số hạng đầu là $$a$$ và công sai $$d$$ sẽ chứa các số đồng dư với $$a_0$$ modulo $$d$$. Tất nhiên, để nhận được mọi số đồng dư với $$a$$ modulo $$d$$ ta sẽ phải mở rộng cấp số cộng về bên trái, tức là xét cả các số có dạng $$a - kd, k > 0$$. Từ nhận xét này ta có thể đặt một câu hỏi mới bằng cách thay đổi điều kiện của bài toán P268 như sau. Thay vì xét các dãy số mà các số hạng của nó được đánh số bởi $$1, 2, \dots$$ ta xét dãy vô hạn về cả hai phía – như vậy, các số hạng được đánh số bởi các số nguyên:

$$(a_n)_{n \in \mathbb{Z}}.$$

Các suy luận ở trên gợi cho chúng ta câu hỏi sau đây:

**Bài toán 3.** Hỏi tồn tại hay không một dãy vô hạn về cả hai phía, không tuần hoàn (từ bất kỳ vị trí nào) nhưng mỗi số hạng của nó đều lặp lại theo một chu kỳ nào đó của riêng mình?

Chú ý, công thức

$$a_n = v_2(n), \quad n \in \mathbb{Z},$$

không cho ta một dãy thỏa mãn điều kiện bài toán trên (tại sao)?

Một số bài toán khác.

**Bài toán 4.** Với mỗi số tự nhiên $$n$$, ký hiệu $$S_m(n)$$ là tổng các lũy thừa bậc $$m$$ của các chữ số của $$n$$.

1) Chứng minh rằng dãy $$a_0 = n > 0$$, $$a_{k+1} = S_m(a_k)$$ tuần hoàn bắt đầu từ một số hạng nào đó.
2) Chứng minh rằng chỉ có một số hữu hạn chu kỳ có thể.

**Bài toán 5.** Cho đa thức $$P(x)$$ với hệ số nguyên. Với mỗi $$n \in \mathbb{N}$$ ký hiệu $$a_n$$ là tổng các chữ số của $$P(n)$$. Chứng minh rằng tồn tại số lặp vô hạn lần trong dãy $$(a_n)$$.

---

## Lời giải, đáp án (Phần bài tập bài Dãy số — Phần I)

*Trang 39 (tiếp theo ở trang 63):*

**14.** b) Số tiền cha Carlo phải thưởng là $$4.294.967.295\text{ đ}$$ (hơn 4 tỷ đồng), chắc là cha không giữ nổi lời hứa.

**15.** Gọi $$d$$ là công sai của cấp số cộng. Theo giả thiết, các phần tử của cấp số cộng đã cho là tập các số chia $$d$$ dư 1. Tại sao trong đó lại luôn có một cấp số nhân độ dài tùy ý?

**16.** Hãy thử giải bài toán với những giá trị $$n$$ để tìm ra quy luật.

**17.** Gọi $$a_n$$ là độ dài đoạn đường (tính bằng $$\text{km}$$) đã được rải nhựa sau ngày thứ $$n$$. Thế thì $$a_{n+1} = a_n + 1/a_n$$. Từ đó $$a_{n+1}^2 > a_n^2 + 2$$, vậy dãy $$a_n$$ tiến ra vô cùng.

[^1]: Ngài cũng suy luận một cách đơn giản là nếu giá trị bằng 3 thì trước đó dãy tăng sẽ đụng các ô $$4, 8, 12, 16, \dots$$
[^2]: $$(d, d')$$ ký hiệu ước số chung lớn nhất của hai số tự nhiên $$d, d'$$.
