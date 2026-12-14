---
layout: pi_article
issue_slug: "tap1-so12"
volume: 1
issue: 12
year: 2017
slug: "can-toi-thieu-bao-nhieu-bong-dien"
section: "Giải toán cùng bạn"
title: "Cần tối thiểu bao nhiêu bóng điện?"
author: "Nguyễn Khắc Minh"
pages: "13-17"
lang: vi
permalink: /pi/tap1-so12/can-toi-thieu-bao-nhieu-bong-dien/
---

Trong bài viết này, chúng tôi sẽ chia sẻ cùng bạn đọc những suy nghĩ xung quanh việc đi tìm lời giải cho thách thức **P84** (Tạp chí Pi tập 1, số 8, tháng 8/2017, trang 19), cũng như những tìm tòi nhằm khai thác thách thức đó.

> **P84.** Một cánh đồng trồng thanh long có dạng một bảng ô vuông kích thước $$2017 \times 2018$$ (bảng có $$2017 \times 2018$$ ô vuông đơn vị). Ta gọi mỗi đỉnh của mỗi ô vuông đơn vị là một nút. Để chiếu sáng cánh đồng về ban đêm, người ta cắm những cái que ở các nút (ở một nút cắm một que), ở đầu mỗi que có treo một bóng điện. Biết rằng mỗi bóng điện chỉ có thể chiếu sáng toàn bộ các ô vuông đơn vị có chung nút mà ở đó có cắm que treo bóng điện ấy.
>
> Hỏi cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ cánh đồng, kể cả trong trường hợp không may có một bóng điện bị cháy?

## Phân tích tìm lời giải

Mỗi bóng điện có thể chiếu sáng tối đa một hình vuông kích thước $$2 \times 2$$ (Hình 1). Điều này gợi ý chia bảng thành các hình vuông $$2 \times 2$$ và các hình chữ nhật $$1 \times 2$$ (Hình 2).

![Hình 1 và Hình 2: Vùng chiếu sáng của một bóng và cách chia bảng](/public/pi/tap1-so12/figures/bong-dien-hinh-1-2.svg)

Tuy nhiên, bài toán yêu cầu tính đến "rủi ro" (nếu một bóng bị cháy thì toàn bộ cánh đồng vẫn phải được chiếu sáng). Do đó mỗi ô vuông đơn vị phải được chiếu sáng bởi ít nhất 2 bóng điện!

Khảo sát các mảnh nhỏ:
- Với một hình vuông $$2 \times 2$$, cần ít nhất **3 bóng** (có 2 kiểu bố trí như Hình 3a và Hình 3b).
- Với một hình chữ nhật $$1 \times 2$$, cần ít nhất **2 bóng** (bố trí duy nhất như Hình 4).

![Hình 3a, 3b và Hình 4: Bố trí dự phòng cho 2x2 và 1x2](/public/pi/tap1-so12/figures/bong-dien-hinh-3-4.svg)

Nhưng nếu dùng công thức $$s = 3u + 2v$$ thì lại chưa tối ưu, vì các bóng nằm trên biên giữa hai hình vuông $$2 \times 2$$ chung cạnh có thể dùng chung! Chẳng hạn, 2 hình vuông $$2 \times 2$$ liên tiếp chỉ cần 5 bóng (Hình 5a), 3 hình vuông $$2 \times 2$$ liên tiếp chỉ cần 7 bóng (Hình 6a). Tổng quát, dãy gồm $$n$$ hình vuông $$2 \times 2$$ nằm liên tiếp chỉ cần $$3n - (n - 1) = 2n + 1$$ bóng.

![Hình 5a và Hình 6a: Dùng chung bóng giữa các hình vuông 2x2 liên tiếp](/public/pi/tap1-so12/figures/bong-dien-hinh-5-6.svg)

Còn dãy gồm $$n$$ hình chữ nhật $$1 \times 2$$ nằm liên tiếp cần $$2n$$ bóng. Chia bảng $$2017 \times 2018$$ thành $$2018 : 2 = 1009$$ dải dọc kích thước $$2017 \times 2$$ (mỗi dải gồm 1008 hình vuông $$2 \times 2$$ và một hình chữ nhật $$1 \times 2$$), ta thu được cách bố trí gồm:

$$(2 \times 1008 + 2) \times (2018 : 2) = 2036162 \text{ (bóng)},$$

như minh họa ở Hình 9.

Để chứng minh chặt chẽ rằng không thể dùng ít hơn $$2036162$$ bóng, ta chọn một tập các ô vuông đơn vị đôi một không có chung nút (gọi là *ô đen*, Hình 10).

![Hình 9 và Hình 10: Bố trí 2036162 bóng và tập các ô đen độc lập](/public/pi/tap1-so12/figures/bong-dien-hinh-9-10.svg)

## Lời giải bài P84

Tô đen một số ô vuông đơn vị của bảng như ở Hình 10. Do điều kiện khi có một bóng điện bị cháy thì toàn bộ cánh đồng vẫn được chiếu sáng, mỗi ô đen cần tối thiểu 2 bóng điện đảm bảo chiếu sáng. Vì không có hai ô đen nào có chung nút, không có bóng điện nào chiếu sáng được hai ô đen khác nhau. Do đó số bóng điện tối thiểu cần dùng không ít hơn $$2s$$, trong đó $$s$$ là số ô đen.

Dễ thấy số ô đen là:

$$s = \left(\frac{2017 - 1}{2} + 1\right) \times \frac{2018}{2} = 1009 \times 1009 = 1018081.$$

Do đó số bóng điện cần dùng không ít hơn $$2s = 2036162$$. Mặt khác, cách bố trí $$2036162$$ bóng điện như ở Hình 9 thỏa mãn yêu cầu đề bài.

Vậy số bóng điện tối thiểu cần dùng là **$$2036162$$**. $$\square$$

---

## Khai thác bài toán

Từ P84, hướng khai thác tự nhiên là khái quát kích thước bảng thành $$p \times q$$ với $$p, q$$ nguyên dương bất kỳ:

> **Bài toán khái quát.** Cho các số nguyên dương $$p$$ và $$q$$. Một cánh đồng trồng thanh long có dạng bảng ô vuông kích thước $$p \times q$$. Hỏi cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ cánh đồng, kể cả trong trường hợp không may có một bóng điện bị cháy?

Bạn đọc hãy thử giải bài toán khái quát này và tìm thêm các hướng khai thác khác; Tạp chí Pi sẽ trở lại vấn đề này trong phần 2 ở số tiếp theo.
