---
layout: pi_article
issue_slug: "tap8-so07-08"
section: "Toán của Bi"
title: "Phép dời hình và công thức tính diện tích — Phần V: Công thức tính diện tích"
authors: "Ngô Văn Minh, Phan Ngọc Minh và Nguyễn Thị Nhung"
pages: "12–18"
lang: vi
permalink: /pi/tap8-so07-08/02-phep-doi-hinh-va-cong-thuc-tinh-dien-tich-phan-5/
---

Trong các số trước của tạp chí *Pi*, Toán của Bi đã giới thiệu đến các bạn nhỏ những phép dời hình cơ bản: phép phản xạ, phép đối xứng tâm, phép quay và phép tịnh tiến. Một trong những tính chất quan trọng của những phép dời hình này là không làm thay đổi diện tích của những hình đã cho. Bài viết này sẽ sử dụng tính chất quan trọng này của những phép dời hình để xây dựng công thức tính diện tích của những hình cơ bản như: hình chữ nhật, hình bình hành, hình tam giác và hình thang.

## 5.1. Diện tích hình vuông

Trước hết ta công nhận hình vuông đơn vị — hình vuông có cạnh là $$1$$ (đơn vị độ dài) — có diện tích là $$1$$ (đơn vị diện tích). Ví dụ, hình vuông cạnh $$1\text{ cm}$$ có diện tích $$1\text{ cm} \times 1\text{ cm} = 1\text{ cm}^2$$ (centimét vuông).

### Tính diện tích hình vuông theo cạnh hình vuông

Từ diện tích của hình vuông đơn vị ta có thể tính được diện tích của một hình vuông bất kỳ. Giả sử ban đầu ta có một hình vuông có cạnh là $$1\text{ cm}$$. Bây giờ ta tăng độ dài cạnh của hình vuông này lên $$2\text{ cm}$$, thì khi đó cần phải dùng $$4$$ hình vuông đơn vị mới có thể "lấp đầy" hình vuông cạnh $$2\text{ cm}$$ này. Nếu ta tăng tiếp độ dài cạnh hình vuông lên $$3\text{ cm}$$ thì sẽ cần tới $$9$$ hình vuông đơn vị. Tương tự như trên, các bạn nhỏ có đoán được cần bao nhiêu hình vuông đơn vị để lấp đầy hình vuông cạnh $$10\text{ cm}$$ không?

Từ những ví dụ trên, chúng ta rút ra nhận xét: Nếu một hình vuông có độ dài cạnh là $$a$$ (đơn vị độ dài) thì diện tích của nó bằng $$a \times a$$ (đơn vị diện tích).

### Tính diện tích hình vuông theo độ dài đường chéo

Theo các bạn nhỏ, nếu như chưa biết độ dài cạnh của hình vuông, nhưng lại biết độ dài đường chéo của nó, thì liệu có thể tính được diện tích của hình vuông đó hay không?

Ý tưởng là chúng ta vẫn dựa vào cách tính thứ nhất, bằng cách "cắt" hình vuông theo đường chéo $$d$$ thành hai tam giác vuông cân, rồi lấy tam giác vuông cân đó "lấp đầy" để thu được một hình vuông cạnh $$d$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-02-square.svg" alt="Tính diện tích hình vuông theo cạnh và theo đường chéo">
  <figcaption>Hình 1–7: Lấp đầy hình vuông bằng hình vuông đơn vị và tính diện tích hình vuông theo đường chéo \(d\).</figcaption>
</figure>

Rõ ràng ta phải cần $$4$$ tam giác vuông cân màu xanh thì mới tạo ra được hình vuông màu cam. Nói cách khác, diện tích của hình vuông màu cam gấp $$2$$ lần diện tích hình vuông màu xanh.

Như vậy, nếu biết được độ dài đường chéo $$d$$ của một hình vuông cho trước thì diện tích của nó sẽ bằng:

$$S = \frac{d \times d}{2}.$$

Như vậy ta có thể tính diện tích hình vuông cạnh $$a$$, đường chéo $$d$$ bằng hai cách sau:

$$S = a \times a = \frac{d \times d}{2}.$$

## 5.2. Diện tích hình chữ nhật

Diện tích của hình chữ nhật cũng được tính dựa vào diện tích của các hình vuông đơn vị. Để xây dựng ra công thức tính diện tích, ta xét một ví dụ cụ thể cho hình chữ nhật có chiều dài bằng $$7$$, chiều rộng bằng $$1$$: rõ ràng ta cần $$7$$ hình vuông đơn vị để "lấp đầy" nó. Nếu tăng chiều dài bằng $$8$$ đơn vị và chiều rộng bằng $$5$$ đơn vị thì sẽ cần tới $$40$$ hình vuông đơn vị.

Đến đây các bạn nhỏ đã đoán ra được công thức tính diện tích của hình chữ nhật rồi đúng không? Một hình chữ nhật có chiều dài $$a$$ và chiều rộng $$b$$ có diện tích bằng:

$$S = a \times b.$$

## 5.3. Diện tích hình bình hành

Bây giờ chúng ta sẽ xác định diện tích của một hình tổng quát hơn hình chữ nhật là hình bình hành. Nhắc lại rằng hình bình hành là hình có hai cặp cạnh đối diện song song với nhau. Từ một đỉnh, chẳng hạn đỉnh $$A$$, ta hạ $$AH$$ vuông góc với cạnh đối diện $$DC$$. Khi đó $$AH$$ được gọi là đường cao ứng với cạnh $$DC$$.

Ý tưởng tìm diện tích hình bình hành là chúng ta cắt hình bình hành ra thành các hình nhỏ hơn theo một cách nào đó, rồi vận dụng các phép biến hình đưa về bài toán tính diện tích hình chữ nhật mà ta đã biết công thức. Chẳng hạn như ở hình vẽ dưới đây, ta kẻ một đường cao cắt hình bình hành thành hai phần, sau đó dùng phép tịnh tiến "trượt" phần màu xanh sang bên phải của phần màu cam.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-02-rect-para.svg" alt="Diện tích hình chữ nhật và cách cắt ghép hình bình hành thành hình chữ nhật">
  <figcaption>Hình 8–15: Diện tích hình chữ nhật và cách dùng phép tịnh tiến biến hình bình hành thành hình chữ nhật có cùng diện tích.</figcaption>
</figure>

Dễ thấy đây là hình chữ nhật có chiều dài bằng $$7$$, chiều rộng bằng $$5$$. Vì vậy diện tích hình bình hành sẽ bằng diện tích hình chữ nhật và bằng $$7 \times 5 = 35$$ (đơn vị diện tích). Từ đây, ta có diện tích của hình bình hành $$ABCD$$:

$$S(\text{hình bình hành}) = DC \times AH,$$

trong đó $$AH$$ là đường cao kẻ từ $$A$$. Vậy diện tích của hình bình hành bằng tích của một cạnh đáy và đường cao tương ứng với nó.

## 5.4. Diện tích hình tam giác

Chúng ta tiếp tục xây dựng công thức tính diện tích tam giác theo công thức tính diện tích của hình bình hành ở trên. Có một vài cách xây dựng, chẳng hạn ta đang muốn tính diện tích của tam giác $$ABC$$ màu hồng. Bằng cách thực hiện phép đối xứng tâm $$O$$ là trung điểm của cạnh $$AC$$, tam giác $$ABC$$ sẽ biến thành tam giác $$CDA$$ và thu được $$ABCD$$ là hình bình hành.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-02-tri-1.svg" alt="Tính diện tích tam giác bằng phép đối xứng tâm">
  <figcaption>Hình 16–18: Ghép hai tam giác bằng nhau qua phép đối xứng tâm thành hình bình hành \(ABCD\).</figcaption>
</figure>

Dễ thấy diện tích hình tam giác bằng một nửa diện tích hình bình hành có cùng chiều cao và đáy. Vậy diện tích hình tam giác $$ABC$$ có công thức là:

$$S(\text{hình tam giác}) = \frac{1}{2} \times BC \times AH.$$

Diện tích của tam giác bằng một nửa tích của một cạnh và đường cao tương ứng với nó.

Ngoài ra ta cũng có thể thực hiện cách phân chia như sau: để tính diện tích của tam giác $$ABC$$, đầu tiên ta kẻ đường cao $$AH$$ rồi chia tam giác làm hai tam giác $$AHC$$ và $$AHB$$. Tiếp đó, tại trung điểm $$E$$ của đường cao $$AH$$, kẻ đường thẳng $$FG$$ song song với đáy $$BC$$. Cuối cùng, ta quay tam giác $$AFG$$ quanh tâm $$G$$ (hoặc $$F$$) một góc $$180^\circ$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-02-tri-2.svg" alt="Cách thứ hai cắt ghép tam giác thành hình bình hành và Bài tập 5.1">
  <figcaption>Hình 19–23: Cắt tam giác theo đường trung bình song song đáy, quay \(180^\circ\) để tạo hình bình hành và hình minh họa cho Bài tập 5.1.</figcaption>
</figure>

Kết quả thu được là hình bình hành $$CF'GB$$ có chiều cao bằng một nửa chiều cao của tam giác $$ABC$$ ban đầu. Vậy diện tích tam giác vẫn là:

$$S(\text{hình tam giác}) = \frac{1}{2} \times BC \times AH.$$

Ngoài cách tính diện tích tam giác từ hình bình hành như trên, chúng ta cũng có thể đưa ra công thức tính diện tích tam giác trực tiếp từ hình chữ nhật. Các em hãy cùng xây dựng công thức diện tích tam giác theo cách này bằng cách làm bài tập sau nhé.

**Bài tập 5.1.** Xây dựng công thức tính diện tích mỗi tam giác (trong Hình 23) theo công thức diện tích hình chữ nhật.

## 5.5. Diện tích hình thang

Hình cuối cùng trong bài viết này giới thiệu cách xây dựng công thức tính diện tích là hình thang. Như các em đã biết, hình thang là một tứ giác có một cặp cạnh đối diện song song. Ta cũng thấy ngay một nhận xét đó là hình bình hành là một hình thang đặc biệt, với hai cặp cạnh đối diện song song.

Bằng cách thực hiện phép quay $$180^\circ$$ tam giác $$BCE$$ quanh tâm là trung điểm $$E$$ của cạnh $$CD$$ (hoặc cạnh bên), hình thang đã "biến" thành một hình tam giác có chiều cao giữ nguyên, nhưng độ dài đáy bằng tổng của đáy nhỏ với đáy lớn. Do đó diện tích hình thang được tính bằng:

$$S(\text{hình thang}) = \frac{(\text{đáy lớn} + \text{đáy nhỏ}) \times \text{chiều cao}}{2}.$$

Như vậy diện tích của một hình thang bằng một nửa tích của tổng hai đáy và chiều cao của nó.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-02-trap.svg" alt="Xây dựng công thức diện tích hình thang bằng phép quay và chia hình thang vuông">
  <figcaption>Hình 24–27: Biến hình thang thành tam giác bằng phép quay \(180^\circ\) và chia hình thang vuông thành hình chữ nhật cùng tam giác vuông.</figcaption>
</figure>

Ta có thể xây dựng công thức tính diện tích hình thang bằng cách khác như sau. Ví dụ như ta cần tính diện tích hình thang vuông $$ABCD$$ (Hình 26). Ta sẽ chia hình thang $$ABCD$$ thành hình chữ nhật $$ABHD$$ và hình tam giác vuông $$BHC$$ (Hình 27). Suy ra diện tích hình thang $$ABCD$$:

$$S_{ABCD} = S_{ABHD} + S_{BHC} = DH \times BH + \frac{1}{2} \times HC \times BH = \frac{(2 \times DH + HC) \times BH}{2} = \frac{(DC + AB) \times BH}{2}.$$

**Bài tập 5.2.** Đưa ra công thức tính diện tích hình thang $$ABCD$$ (Hình 28) theo công thức diện tích hình chữ nhật và diện tích hình tam giác.

Một phương án khác để xây dựng công thức hình thang là ta chia hình thang thành hai tam giác dọc theo đường chéo của nó. Các em hãy làm bài tập sau để xem công thức theo cách này có giống các cách chúng ta vừa trình bày ở trên không nhé.

**Bài tập 5.3.** Lập công thức tính diện tích hình thang từ công thức tính diện tích tam giác bằng cách chia hình thang theo đường chéo của nó (Hình 29).

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-02-bt52-53.svg" alt="Hình 28 cho Bài tập 5.2 và Hình 29 cho Bài tập 5.3">
  <figcaption>Hình 28 và Hình 29: Hình thang \(ABCD\) trên lưới ô vuông và cách chia hình thang theo đường chéo thành hai tam giác \(S_1, S_2\).</figcaption>
</figure>

Bài viết này đã giới thiệu cách xây dựng công thức diện tích một số hình cơ bản, thông qua diện tích của hình vuông đơn vị và những phép dời hình. Từ định nghĩa diện tích hình vuông đơn vị, ta mở rộng ra diện tích hình vuông có cạnh bất kỳ, rồi diện tích hình chữ nhật, hình bình hành, tam giác và cuối cùng là hình thang một cách rất trực giác. Hy vọng bài viết sẽ không những giúp các em nhớ về công thức tính diện tích một cách dễ dàng mà còn có thể tự mình xây dựng được những công thức này một cách rất tự nhiên.
