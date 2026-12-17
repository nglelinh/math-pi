---
layout: pi_article
issue_slug: "tap8-so06"
section: "Lịch sử Toán học"
title: "Hình học Phi Euclid — Phần III: Kiểm chứng sự tồn tại"
author: "Lê Vũ Minh Trí và Nguyễn Duy Anh"
pages: "47–52"
lang: vi
permalink: /pi/tap8-so06/hinh-hoc-phi-euclid-phan-iii-kiem-chung-su-ton-tai/
---

*Lê Vũ Minh Trí và Nguyễn Duy Anh (THPT chuyên Hà Nội – Amsterdam).*

Trong phần còn lại của hành trình, chúng ta sẽ cùng đi qua một chứng minh cho định lý quan trọng nhất khẳng định sự *"đúng đắn"* của vũ trụ mới hình học hyperbolic:

**Định lý toán học siêu hình** *(Metamathematics)*: *Nếu các tiên đề của hình học Euclid không dẫn tới mâu thuẫn nào, thì các tiên đề của hình học hyperbolic cũng vậy.*

## Tiên đề của hình học Euclid

Khi nền toán học phát triển và logic chặt chẽ hơn, con người dần hiểu ra rằng một chứng minh phụ thuộc vào hình vẽ và các ngộ nhận trực quan sẽ không chính xác. Năm tiên đề Euclid đưa ra còn chưa đủ chặt chẽ:

- **Định lý 1** (*Elements*): Dựng tam giác đều cạnh $$AB$$ bằng cách lấy giao điểm $$C$$ của đường tròn $$(A; AB)$$ và $$(B; BA)$$. Euclid đã không chứng minh sự tồn tại của giao điểm $$C$$ — điều này đòi hỏi một tiên đề về **tính liên tục**.
- **Định lý 4** (cạnh–góc–cạnh): Euclid dùng phép *"dịch chuyển"* tam giác vốn chưa được quy định trong năm tiên đề. Trong hệ tiên đề hiện đại, tiêu chuẩn bằng nhau của tam giác được đặt làm tiên đề về quan hệ *"bằng nhau"*.

Ngoài ra, ta cần quy định các tiên đề cho quan hệ **nằm trên / đi qua (NTĐQ)** với bốn khái niệm nguyên thủy (*điểm, đường, nằm trên, đi qua*):

0. Điểm $$P$$ nằm trên đường thẳng $$l \Leftrightarrow$$ Đường thẳng $$l$$ đi qua điểm $$P$$.
1. Với hai điểm $$P, Q$$ phân biệt bất kỳ, tồn tại đúng 1 đường thẳng đi qua cả $$P$$ và $$Q$$.
2. Có ít nhất hai điểm phân biệt nằm trên một đường thẳng $$l$$ bất kỳ.
3. Tồn tại ba điểm phân biệt sao cho không có đường thẳng nào đi qua đồng thời cả ba điểm này.

## Ví dụ cho mô hình

Một **mô hình** là một cách gán các khái niệm nguyên thủy và quan hệ cơ bản với các đối tượng cụ thể sao cho mọi tiên đề đều trở thành mệnh đề đúng:

- **Mô hình 3 điểm (tính chất elliptic):** Mỗi *"điểm"* là một trong ba nhà toán học Gauss, Bolyai, Lobachevsky; mỗi *"đường"* là một cặp hai người. Mọi cặp đường đều có giao điểm.
- **Mô hình 4 điểm (tính chất Euclid):** 4 điểm $$A, B, C, D$$ với 6 đường thẳng nối từng cặp; qua $$C$$ ngoài $$AB$$ có đúng một đường thẳng $$CD$$ không cắt $$AB$$.
- **Mô hình 5 điểm (tính chất hyperbolic):** 5 điểm $$A, B, C, D, E$$; qua $$C$$ ngoài $$AB$$ có hai đường $$CD, CE$$ đều không cắt $$AB$$ (không tính giao điểm nằm ngoài tập 5 điểm).

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig13-models-345.svg" alt="Ba mô hình hữu hạn minh họa tính chất elliptic, Euclid và hyperbolic" loading="lazy"/>
  <figcaption>Ba mô hình hữu hạn cho hệ tiên đề NTĐQ: 3 điểm (elliptic), 4 điểm (Euclid) và 5 điểm (hyperbolic).</figcaption>
</figure>

## Từ tỷ số kép tới một nửa địa cầu

Với ba điểm $$A, B, C$$ thẳng hàng, tỷ số đơn $$(AB, C) = \frac{\overline{CA}}{\overline{CB}}$$; với bốn điểm $$A, B, C, D$$ thẳng hàng, **tỷ số kép** được định nghĩa là:

$$(AB, CD) = \frac{(AB, C)}{(AB, D)} = \frac{\overline{CA}}{\overline{CB}} : \frac{\overline{DA}}{\overline{DB}}.$$

Nhờ định lý hàm số sin, phép chiếu xuyên tâm bảo toàn tỷ số kép, cho phép mở rộng tỷ số kép cho chùm đường thẳng $$O(ab, cd)$$ và cho bốn điểm trên đường tròn. Để xử lý trường hợp đường cắt song song với một tia của chùm, người ta bổ sung **điểm vô cùng** — giao điểm chung của các đường thẳng song song — cùng với **đường thẳng ở vô cùng** chứa tất cả các điểm vô cùng. Không gian thu được gọi là **mặt phẳng xạ ảnh**.

Xét một mặt cầu tâm $$O$$ tiếp xúc mặt phẳng xạ ảnh tại điểm $$N$$. Phép chiếu xuyên tâm $$O$$ biến mỗi điểm $$M$$ của mặt phẳng thành giao điểm $$M'$$ của $$OM$$ với bán cầu chứa $$N$$, đồng thời quy ước hai điểm đối tâm trên đường xích đạo là một điểm duy nhất. Ta thu được một mô hình của hình học **elliptic** ngay trên nửa mặt cầu — nơi mọi "đường thẳng" (các đường tròn lớn) đều cắt nhau.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig14-hemisphere-proj.svg" alt="Phép chiếu xuyên tâm từ mặt phẳng tiếp xúc lên bán cầu" loading="lazy"/>
  <figcaption>Phép chiếu xuyên tâm \(O\) từ mặt phẳng xạ ảnh lên bán cầu tiếp xúc tại \(N\).</figcaption>
</figure>

## 4. Mô hình Beltrami–Klein

Xét đường tròn $$\gamma$$ tâm $$O$$, bán kính $$R$$ trên mặt phẳng Euclid. Trong **mô hình Beltrami–Klein**:

- **Điểm** là các điểm nằm *bên trong* đường tròn $$\gamma$$ (tức $$OX < R$$).
- **Đường thẳng** là các **dây mở** của $$\gamma$$ (dây cung bỏ đi hai đầu mút nằm trên $$\gamma$$).
- Các quan hệ **nằm trên** và **nằm giữa** giữ nguyên như trong hình học Euclid.

Để chứng minh tính phi mâu thuẫn tương đối của hình học hyperbolic, ta dịch mọi tiên đề hyperbolic sang ngôn ngữ của mô hình Beltrami–Klein và chứng minh chúng là các định lý của hình học Euclid. Chẳng hạn, *Tiên đề NTĐQ 1 (Klein)* — qua hai điểm phân biệt $$A, B$$ bên trong $$\gamma$$ có duy nhất một dây mở của $$\gamma$$ — đúng ngay theo nguyên lý liên tục đường thẳng – đường tròn của hình học Euclid.

Trong mô hình này, tiên đề song song hyperbolic hiện lên vô cùng trực quan: với dây mở $$AB$$ và điểm $$P$$ nằm ngoài $$AB$$, có vô số dây mở qua $$P$$ không cắt $$AB$$, bị kẹp giữa hai **đường song song giới hạn** là các dây mở $$AE$$ và $$BF$$.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig15-beltrami-klein.svg" alt="Mô hình Beltrami-Klein với hai đường song song giới hạn AE và BF qua P" loading="lazy"/>
  <figcaption>Mô hình Beltrami–Klein: hai dây mở \(AE\) và \(BF\) qua \(P\) là hai đường song song giới hạn với dây mở \(AB\).</figcaption>
</figure>

Một khi mọi tiên đề của hình học hyperbolic đều trở thành định lý đúng trong mô hình Beltrami–Klein (xây dựng hoàn toàn trong hình học Euclid), bất kỳ mâu thuẫn nào của hình học hyperbolic cũng sẽ kéo theo một mâu thuẫn trong hình học Euclid. Do đó, hình học hyperbolic phi mâu thuẫn tương đối với hình học Euclid.

## Tài liệu tham khảo

1. Marvin Jay Greenberg. *Euclidean and Non-Euclidean Geometries — Development and History*.
2. David M. Burton. *The History of Mathematics: An Introduction*.
