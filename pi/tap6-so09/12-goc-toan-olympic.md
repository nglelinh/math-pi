---
layout: pi_article
issue_slug: "tap6-so09"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "42–43"
lang: vi
permalink: /pi/tap6-so09/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong kỳ thi Olympic Toán Liên bang Nga năm học 2021 – 2022 đăng trong số báo 5/2022.

**OC10.** *(Lớp 6)* Ở một đất nước có những con rồng sinh sống, mỗi con có một trong ba màu: đỏ, xanh lá cây hoặc xanh lam. Mỗi con rồng có ba đầu, mỗi cái đầu luôn nói thật hoặc luôn nói dối. Hơn nữa, mỗi con rồng đều có ít nhất một cái đầu luôn nói thật. Một hôm, 530 con rồng ngồi quanh một bàn tròn và các đầu của mỗi con đều nói:

- Đầu thứ nhất: "Ngồi sát bên trái tôi là một con rồng xanh lá cây."
- Đầu thứ hai: "Ngồi sát bên phải tôi là một con rồng xanh lam."
- Đầu thứ ba: "Không có con rồng đỏ nào ngồi cạnh tôi."

Hỏi có thể có nhiều nhất bao nhiêu con rồng đỏ ngồi trong bàn?

*Lời giải.* Giả sử $$A$$ là một con rồng đỏ bất kỳ. Ta nhận xét rằng con rồng ngồi sát bên trái của $$A$$ có đầu thứ hai và ba nói dối, do đó đầu thứ nhất phải nói thật. Như vậy ngồi sát bên trái của con rồng này là một con rồng xanh lá cây, giả sử là $$B$$. Lý luận tương tự, ta thấy cũng có một con rồng $$C$$ màu xanh lam ngồi bên phải $$A$$ và cách $$A$$ một vị trí.

Như vậy, với mỗi con rồng đỏ $$A$$, ta tìm được một bộ ba con rồng ngồi cách nhau 1 vị trí theo chiều kim đồng hồ là $$C, A, B$$ và có màu tương ứng là xanh lam, đỏ, xanh lá cây. Dễ nhận thấy không có con rồng nào thuộc hai bộ ba khác nhau. Do đó nếu $$k$$ là số rồng đỏ thì $$3k \le 530$$, tức là $$k \le 176$$.

Giá trị lớn nhất này đạt được khi ta có hai con rồng xanh lam và xanh lá cây ở 175 khoảng giữa của 176 con rồng đỏ, riêng một khoảng giữa xếp 4 con rồng xanh lam và xanh lá cây (xem hình vẽ).

![Vòng tròn các con rồng bài OC10](/public/pi/tap6-so09/figures/fig25-oc10-vong-tron-rong.svg)

**OC11.** Người ta cắt một dải hình chữ nhật có chiều dài 16 thành hai dải dài 9 và 7. Hai dải này được đặt trên bàn như hình vẽ bên. Biết rằng diện tích của phần chỉ bị che phủ bởi dải bên trái là 27 và diện tích của phần chỉ bị che phủ bởi dải bên phải là 18. Tìm diện tích của phần được che phủ bởi cả hai dải.

![Hai dải băng bài OC11](/public/pi/tap6-so09/figures/fig26-oc11-hai-dai-bang.svg)

*Lời giải.* Vì hai dải băng đều là các hình chữ nhật có một cạnh bằng nhau nên tỷ lệ diện tích giữa dải băng bên trái và dải băng bên phải là $$\frac{9}{7}$$. Gọi $$S$$ là diện tích phần bị che phủ bởi cả hai dải băng, ta có

$$\frac{27 + S}{18 + S} = \frac{9}{7}.$$

Từ đó ta tìm được $$S = 13{,}5$$.

**OC12.** *(Lớp 7)* Có bảy hộp xếp quanh một vòng tròn, mỗi hộp chứa một số đồng xu. Hình bên dưới cho biết có bao nhiêu đồng xu trong mỗi hộp.

Mỗi lần, ta được phép di chuyển một đồng xu sang một trong hai hộp liền kề. Hỏi cần di chuyển ít nhất bao nhiêu lần để số đồng xu trong tất cả các hộp bằng nhau?

![Bảy hộp xu bài OC12](/public/pi/tap6-so09/figures/fig27-oc12-bay-hop-xu.svg)

*Lời giải.* Có tổng cộng 91 đồng xu, do đó khi số đồng xu trong mỗi hộp bằng nhau thì mỗi hộp có đúng 13 đồng xu. Như vậy những hộp ban đầu chứa lớn hơn 13 đồng xu thì số đồng xu phải chuyển đi ít nhất bằng số chênh lệch so với 13. Từ hộp chứa 20 đồng xu, gọi là hộp $$M$$, phải có ít nhất 7 đồng chuyển đi. Xét hai hộp ở hai bên của hộp $$M$$, tổng số đồng xu trong 2 hộp này ban đầu là 25. Do có 7 đồng xu từ hộp $$M$$ chuyển sang các hộp này, nên phải có ít nhất $$25 + 7 - 2 \times 13 = 6$$ đồng xu được chuyển đi từ hai hộp này.

Cũng lý luận tương tự, từ các hộp chứa 17 và 18 đồng xu phải có lần lượt ít nhất là 4 và 5 đồng xu được chuyển đi. Như vậy, tổng số lần di chuyển không ít hơn $$7 + 6 + 4 + 5 = 22$$.

Ta có thể làm cho tất cả các hộp đều có 13 đồng xu sau đúng 22 lần di chuyển theo sơ đồ dưới đây.

![Sơ đồ di chuyển 22 lần bài OC12](/public/pi/tap6-so09/figures/fig28-oc12-so-do-di-chuyen.svg)

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic Toán thành phố Kiev (Ukraina), năm 2022, dành cho khối lớp 7. Lưu ý rằng hệ thống giáo dục phổ thông của Ukraina và Nga gồm 11 lớp (từ lớp 1 đến lớp 11), do đó khối lớp 7 của họ tương đương với khối lớp 8 của Việt Nam.

**OC19.** Viết phân số $$\frac{1}{2021}$$ thành hiệu của hai phân số tối giản có mẫu số nhỏ hơn.

**OC20.** Có $$n$$ tấm thẻ, trên đó viết lần lượt các số thực (không nhất thiết phân biệt): $$a_1, a_2, \dots, a_n$$. Xét tất cả $$(2^n - 1)$$ cách chọn ra một tập khác rỗng các tấm thẻ và tính tổng các số trên mỗi tập thẻ đã chọn. Hỏi trong số $$(2^n - 1)$$ tổng nhận được có thể có nhiều nhất bao nhiêu số bằng 1?

*Ví dụ:* với 3 tấm thẻ có số $$-1, 2, 2$$, thì các tổng thu được là $$4, 3, 2, 2, 1, 1, -1$$. Do đó có hai tổng bằng 1.

**OC21.** Trong tam giác $$ABC$$, đường trung tuyến $$BM$$ bằng một nửa cạnh $$BC$$. Chứng minh rằng $$\angle ABM = \angle BCA + \angle BAC$$.
