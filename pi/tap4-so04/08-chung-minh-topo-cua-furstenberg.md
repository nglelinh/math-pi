---
layout: pi_article
issue_slug: "tap4-so04"
volume: 4
issue: 4
year: 2020
slug: "chung-minh-topo-cua-furstenberg"
section: "Quán Toán"
title: "Chứng minh tôpô của Furstenberg về sự tồn tại vô hạn số nguyên tố; Đố vui mùa dịch; Giải đáp bài Alice ở xứ sở Diệu kỳ"
author: "Đào Phương Bắc, Hà Huy Khoái"
pages: "54–57"
lang: vi
permalink: /pi/tap4-so04/chung-minh-topo-cua-furstenberg/
---

## Chứng minh tôpô của Furstenberg về sự tồn tại vô hạn số nguyên tố (Đào Phương Bắc)

Hillel Furstenberg (người đồng nhận Giải thưởng Abel 2020) đã đưa ra một chứng minh ngắn gọn nhưng đầy bất ngờ cho định lý Euclid về sự tồn tại vô hạn số nguyên tố bằng ngôn ngữ Tôpô (công bố năm 1955 trên *American Mathematical Monthly*).

### 1. Tôpô trên tập số nguyên $$\mathbb{Z}$$

Xét họ $$\mathcal{B}$$ gồm tất cả các cấp số cộng vô hạn hai phía trong $$\mathbb{Z}$$ dạng:

$$a + m\mathbb{Z} = \{\, a + km \mid k \in \mathbb{Z} \,\}, \qquad a \in \mathbb{Z},\; m \neq 0.$$

Họ $$\mathcal{B}$$ thỏa mãn hai điều kiện làm cơ sở cho một tôpô $$\mathcal{T}$$ trên $$\mathbb{Z}$$:
- Mọi $$a \in \mathbb{Z}$$ đều thuộc $$\mathbb{Z} = 0 + 1\cdot\mathbb{Z} \in \mathcal{B}$$.
- Nếu $$c \in (a + m\mathbb{Z}) \cap (b + n\mathbb{Z})$$ thì $$c \in c + mn\mathbb{Z} \subseteq (a + m\mathbb{Z}) \cap (b + n\mathbb{Z})$$.

Trong tôpô $$\mathcal{T}$$, mọi tập mở khác rỗng đều chứa ít nhất một cấp số cộng vô hạn, do đó **mọi tập mở khác rỗng đều là tập vô hạn**. Hơn nữa, mỗi tập cơ sở $$a + m\mathbb{Z}$$ **vừa mở vừa đóng**, vì phần bù của nó là hợp hữu hạn các cấp số cộng cùng công sai:

$$\mathbb{Z} \setminus (a + m\mathbb{Z}) = \bigcup_{r=1}^{\lvert m \rvert - 1} \big((a+r) + m\mathbb{Z}\big).$$

### 2. Chứng minh của H. Furstenberg

**Định lý (Euclid).** *Có vô hạn số nguyên tố.*

*Chứng minh.* Xét tập hợp:

$$A := \bigcup_{p} A_p,$$

trong đó $$A_p = p\mathbb{Z}$$ và $$p \ge 2$$ chạy trên tất cả các số nguyên tố. Vì mọi số nguyên khác $$\pm 1$$ đều có ít nhất một ước nguyên tố nên:

$$\mathbb{Z} \setminus A = \{1; -1\}.$$

Tập $$\{1; -1\}$$ là tập hữu hạn khác rỗng nên không thể là tập mở (không chứa cấp số cộng nào với công sai khác $$0$$). Suy ra $$A$$ không phải là tập đóng. Do mỗi $$A_p$$ đều đóng và hợp của hữu hạn tập đóng là tập đóng, số các tập $$A_p$$ phải là **vô hạn** — tức tập các số nguyên tố là vô hạn. $$\blacksquare$$

### 3. Liên hệ với chứng minh của Euclid

Nếu "tẩy đi" ngôn ngữ tôpô, đẳng thức:

$$\bigcap_{p \in \mathcal{P}} (\mathbb{Z} \setminus p\mathbb{Z}) = \{\pm 1\}$$

cho thấy vế trái không chứa cấp số cộng nào, trong khi giao của hữu hạn các tập $$\mathbb{Z} \setminus p_1\mathbb{Z}, \dots, \mathbb{Z} \setminus p_k\mathbb{Z}$$ luôn chứa cấp số cộng $$1 + p_1 p_2 \cdots p_k \mathbb{Z}$$ — đó chính là ý tưởng số $$1 + p_1 p_2 \cdots p_k$$ trong chứng minh cổ điển của Euclid.

**Tài liệu tham khảo:**
1. H. Furstenberg, *On the Infinitude of Primes*, Amer. Math. Monthly 62 (1955), 353.
2. K. Conrad, *The "topological" proof of the infinitude of primes*, `https://kconrad.math.uconn.edu/blurbs/ugradnumthy/primestopology.pdf`.

---

## Đố vui mùa dịch (Hà Huy Khoái, trang 56)

Anh chàng Pi đứng bên trong một đa giác lồi có $$2020$$ cạnh, tại mỗi đỉnh có một cô Vy ngồi. Các cô Vy đồng thời lao thẳng đến Pi; Pi nhảy cao $$3{,}14\,\text{m}$$ thoát trong gang tấc nên các cô Vy bắt hụt và lao thẳng tới cạnh đối diện với vị trí mỗi cô xuất phát (kéo dài tia nối đỉnh với vị trí của Pi).

**Bài toán:** Chứng minh rằng luôn tồn tại ít nhất một cạnh của đa giác không có cô Vy nào lao vào (biết rằng Pi không đứng trên đường chéo nào của đa giác).

---

## Giải đáp bài Alice ở xứ sở Diệu kỳ: Chuyện chưa kể (trang 56–57)

*(Xem Tạp chí Pi tập 3 số 2 tháng 2 năm 2019, trang 53)*

Hoàng hậu Q Cơ bắt anh Thợ Làm Mũ chia một mảnh vải hình chữ nhật kích thước $$1 \times \sqrt{2}$$ (tỉ lệ tờ giấy $$A4$$) thành **ba phần bằng nhau** chỉ bằng cách gấp vải.

**Lời giải:** Với hình chữ nhật $$ABCD$$, gọi $$F$$ là trung điểm $$AD$$; giao điểm $$N$$ của đường chéo $$BD$$ và trung tuyến $$BF$$ (hoặc đường nối $$D$$ với trung điểm $$AB$$) chính là **trọng tâm** của tam giác $$ABD$$.

![Gấp hình chữ nhật thành ba phần bằng nhau qua trọng tâm N](/public/pi/tap4-so04/figures/alice-fold-thirds.svg)

Khi kẻ $$NH \perp AD$$ và $$NK \perp AB$$, theo định lý Thales ta có:

$$AH = \frac{1}{3} AD, \qquad AK = \frac{1}{3} AB.$$

Cách gấp này cho phép chia chính xác cạnh hình chữ nhật thành ba phần bằng nhau và **hoàn toàn không phụ thuộc vào kích thước** của hình chữ nhật $$ABCD$$.
