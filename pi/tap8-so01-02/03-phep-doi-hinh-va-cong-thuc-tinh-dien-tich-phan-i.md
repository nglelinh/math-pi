---
layout: pi_article
issue_slug: "tap8-so01-02"
volume: 8
issue: "1-2"
year: 2024
slug: "phep-doi-hinh-va-cong-thuc-tinh-dien-tich-phan-i"
section: "Toán của Bi"
title: "Phép dời hình và công thức tính diện tích (Phần I: Phép dời hình)"
author: "Ngô Văn Minh, Phan Ngọc Minh & Nguyễn Thị Nhung"
pages: "16–20"
lang: vi
permalink: /pi/tap8-so01-02/phep-doi-hinh-va-cong-thuc-tinh-dien-tich-phan-i/
---

*Ngô Văn Minh, Phan Ngọc Minh & Nguyễn Thị Nhung*

Các bạn nhỏ thân mến, tiếp tục với những bài giảng được dạy tại Câu lạc bộ Unicorn Math Circle (UMC), bài viết lần này giới thiệu về chủ đề **Phép dời hình** và ứng dụng trong việc xây dựng công thức tính diện tích của những hình thường gặp. Những phép dời hình cơ bản được giới thiệu trong chuỗi bài viết là: Phép đối xứng trục hay phép phản xạ (*reflection*), phép đối xứng tâm (*point reflection*), phép quay (*rotation*) và phép tịnh tiến (*translation*).

Những phép dời hình được đề cập ở đây chỉ di chuyển hình mà không làm thay đổi hình dạng và kích thước của những hình đã cho, do đó hình mới có diện tích không đổi so với hình cũ. Phép dời hình đầu tiên được giới thiệu trong bài viết này là **phép phản xạ**.

## Phép phản xạ (Phép đối xứng trục)

Phép phản xạ tạo ra một hình mới bằng cách lật hình đã cho thành hình ảnh phản chiếu (*mirror image*) của nó.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig11-refl-tri.svg" alt="Tam giác ABC phản xạ qua trục đối xứng thành A'B'C'" />
  <figcaption>Hình 1. Phép phản xạ tam giác ABC qua trục đối xứng.</figcaption>
</figure>

Trong Hình 1, tam giác $$ABC$$ bên trái bị phản xạ (hay lật) qua đường kẻ màu đỏ để tạo thành tam giác $$A'B'C'$$ bên phải. Đường kẻ màu đỏ đó gọi là *trục phản xạ*, *trục đối xứng* hay *trục gương*. Lưu ý rằng hình ảnh phản xạ nằm ngược lại hoàn toàn với hình ban đầu, nhưng giữ nguyên hình dáng và kích thước, do đó **diện tích của hình phản xạ và hình đã cho là như nhau**.

Quan sát Hình 1, ta thấy hai điểm $$A$$ và $$A'$$ có cùng khoảng cách tới trục phản xạ là $$3$$ đơn vị; tương tự $$B, B'$$ cách $$1$$ đơn vị và $$C, C'$$ cách $$3$$ đơn vị. Hơn nữa các đoạn thẳng nối $$AA'$$, $$BB'$$, $$CC'$$ đều vuông góc với trục phản xạ.

> **Tính chất cơ bản:** Bất cứ khi nào một hình được phản xạ qua trục $$d$$, mỗi cặp điểm tương ứng cách đều trục $$d$$ và đoạn thẳng nối cặp điểm đó vuông góc với trục $$d$$.

## Các ví dụ minh họa

**Ví dụ 1.** Trong ba cặp hình cho trước, cặp hình nào là phản xạ của nhau qua trục tương ứng?
- Tam giác $$A'B'C'$$ là ảnh phản xạ của tam giác $$ABC$$ qua trục $$d$$ nếu các cặp điểm tương ứng cách đều $$d$$ và các đoạn $$AA', BB', CC'$$ vuông góc với $$d$$.
- Nếu đoạn nối cặp điểm tương ứng không vuông góc với trục phản xạ hoặc hai điểm không cách đều trục phản xạ thì hai hình không phải là ảnh phản xạ của nhau.

**Ví dụ 2.** Hình chữ nhật $$A'B'C'D'$$ phải nằm ở vị trí nào để khi dùng phép phản xạ qua trục $$d$$ ta thu được hình chữ nhật $$ABCD$$?

*Lời giải.* Để $$ABCD$$ và $$A'B'C'D'$$ là ảnh phản xạ của nhau qua trục $$d$$ thì $$AA' \perp d$$ và $$A, A'$$ cùng cách $$d$$ một khoảng bằng nhau ($$3$$ đơn vị).

**Ví dụ 3.** Vẽ một hình chữ nhật $$ABCD$$ có $$AB = 4\text{ cm}$$ và $$AD = 3\text{ cm}$$. Xác định ảnh phản xạ của $$ABCD$$ qua các trục đối xứng sau:
- *(a)* Đoạn thẳng $$AB$$: xác định $$D'$$ sao cho $$A$$ là trung điểm $$DD'$$ và $$C'$$ sao cho $$B$$ là trung điểm $$CC'$$; ảnh phản xạ là hình chữ nhật $$ABC'D'$$.
- *(b)* Đoạn thẳng $$BC$$: tương tự, xác định $$A', D'$$ đối xứng với $$A, D$$ qua $$BC$$; ảnh phản xạ là hình chữ nhật $$A'BCD'$$.
- *(c)* Đoạn thẳng $$AC$$: do $$A, C$$ nằm trên trục phản xạ, ta chỉ cần lấy $$D'$$ đối xứng với $$D$$ qua $$AC$$ và $$B'$$ đối xứng với $$B$$ qua $$AC$$; ảnh phản xạ là hình chữ nhật $$AB'CD'$$ (Hình 12).

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig12-refl-rect-diag.svg" alt="Ảnh phản xạ của hình chữ nhật ABCD qua đường chéo AC" />
  <figcaption>Hình 12. Ảnh phản xạ của hình chữ nhật ABCD qua đường chéo AC.</figcaption>
</figure>

**Ví dụ 4.** Hình vuông trong Hình 13 được tạo thành từ $$25$$ ô vuông đơn vị, trong đó $$6$$ ô vuông đã được tô màu. Hãy tô thêm $$3$$ ô vuông nữa để hai nửa của hình vuông phản xạ với nhau qua trục đối xứng $$AB$$.

*Lời giải.* Tìm ảnh phản xạ của từng ô vuông đã tô màu qua đường chéo $$AB$$, ta xác định được ba ô vuông cần tô thêm nằm ở: dòng $$1$$ cột $$3$$, dòng $$2$$ cột $$1$$ và dòng $$5$$ cột $$3$$ (Hình 14).

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig13-refl-grid-5x5.svg" alt="Lưới 5x5 đối xứng qua đường chéo AB trước và sau khi tô thêm 3 ô" />
  <figcaption>Hình 13 và Hình 14. Hoàn thiện tính đối xứng trục trên lưới 5×5.</figcaption>
</figure>

**Ví dụ 5.** Vẽ một tam giác $$ABC$$ (hình $$F$$) và đường thẳng $$d$$ trên một tờ giấy. Gấp tờ giấy dọc theo đường thẳng $$d$$ và dùng một cây kim đâm xuyên qua ba đỉnh $$A, B, C$$. Ký hiệu các điểm ở mặt giấy kia là $$A', B', C'$$ rồi nối lại thành hình $$F'$$. Hình $$F'$$ có là ảnh phản xạ của $$F$$ qua đường thẳng $$d$$ không?

*Lời giải.* Hình $$F'$$ là ảnh phản xạ của $$F$$ qua trục $$d$$ vì khi gấp tờ giấy theo $$d$$ thì $$F'$$ trùng khít với $$F$$, tức là $$F$$ được lật qua đường thẳng $$d$$ để thành $$F'$$.

## Bài tập luyện tập

**Bài tập 1.** Hãy vẽ ảnh phản xạ của hình bình hành $$TUVW$$ qua trục phản xạ nằm ngang trong Hình 16.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig14-refl-ex1-para.svg" alt="Hình bình hành TUVW và trục phản xạ nằm ngang" />
  <figcaption>Hình 16.</figcaption>
</figure>

**Bài tập 2.** Một hình chữ nhật $$A$$ được phản xạ để tạo ra hình chữ nhật $$B$$ (nằm ngang bằng nhau, cách đều một đường thẳng đứng ở chính giữa). Hãy xác định trục đối xứng.

**Bài tập 3.** Cho hình $$F$$ và hình $$F'$$ nằm hai phía của đường thẳng $$s$$ trong ba trường hợp:
1. Hai hình thoi có kích thước khác nhau;
2. Hai hình thang cân có cùng kích thước, một hình hướng lên trên và một hình hướng xuống dưới nhưng lệch ngang nhau;
3. Hai hình chữ nhật $$3 \times 2$$ nằm đối xứng qua đường chéo góc $$45^\circ$$ đi qua một đỉnh chung.

Hỏi trong trường hợp nào $$F'$$ là ảnh phản xạ của $$F$$ qua $$s$$?

**Bài tập 4.** Cho tam giác $$ABC$$ (hoặc hình bình hành $$ABCD$$) trên lưới ô vuông và điểm $$A'$$ là ảnh của $$A$$. Hãy vẽ trục đối xứng $$d$$ của hai điểm $$A$$ và $$A'$$, sau đó vẽ ảnh phản xạ của toàn bộ hình đã cho qua $$d$$.

**Bài tập 5.** Hãy tô thêm đúng hai ô vuông nữa để hình vuông $$4 \times 4$$ trong Hình 20 có đúng hai trục đối xứng.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig15-refl-ex5-4x4.svg" alt="Hình vuông 4x4 với 2 ô đã tô màu" />
  <figcaption>Hình 20.</figcaption>
</figure>
