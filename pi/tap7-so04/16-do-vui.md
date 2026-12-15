---
layout: pi_article
issue_slug: "tap7-so04"
volume: 7
issue: "4"
year: 2023
slug: "do-vui"
section: "Đố vui"
title: "Đố vui"
author: "Nguyễn Thanh Quang (st)"
pages: "64"
lang: vi
permalink: /pi/tap7-so04/do-vui/
---

*Nguyễn Thanh Quang (st)*

**a)** Bình nắm ba đoạn dây giống hệt nhau trong tay, sau đó, bạn nói Minh buộc hai đầu dây, được chọn một cách ngẫu nhiên, ở mỗi bên của nắm tay lại với nhau. Sau khi Minh buộc dây xong thì có hai khả năng xảy ra: các đoạn dây được buộc với nhau thành một đoạn dây dài, hoặc một đoạn không được buộc với hai đoạn còn lại (xem hình minh họa). Hỏi, xác suất để các đoạn dây được buộc thành một đoạn dây dài là bao nhiêu?

![Minh họa 3 đoạn dây](/public/pi/tap7-so04/figures/fig40-do-vui-3-day.svg)

**b)** Bây giờ Bình nắm năm đoạn dây giống hệt nhau trong tay tương tự như trên (ở mỗi bên nắm tay có năm đầu dây). Tương tự, ở mỗi bên nắm tay của Bình, Minh buộc $$2$$ cặp đầu dây lại với nhau, để lại một đầu dây tự do. Khi này, xác suất để có một đoạn dây không được buộc với đoạn dây nào khác là bao nhiêu?

![Minh họa 5 đoạn dây](/public/pi/tap7-so04/figures/fig41-do-vui-5-day.svg)

---

### Lời giải, Đáp án

**a)** Sau khi Bình buộc $$2$$ đầu dây tại một bên của nắm tay, ta có tình huống như sau:

![Lời giải phần a](/public/pi/tap7-so04/figures/fig42-do-vui-giai-a.svg)

Khi Bình buộc hai đầu ở phía bên còn lại của nắm tay, bạn sẽ nối $$A$$ với $$B$$ hoặc $$B$$ với $$C$$, hoặc $$A$$ và $$C$$. Như vậy, có hai trong ba trường hợp các đoạn dây được buộc lại thành một đoạn dây, nghĩa là xác suất cần tìm là $$\frac{2}{3}$$.

**b)** Sau khi Bình buộc $$2$$ cặp đầu dây tại một bên của nắm tay, ta có tình huống như sau:

![Lời giải phần b](/public/pi/tap7-so04/figures/fig43-do-vui-giai-b.svg)

Tiếp theo, ta có thể lập luận tương tự như *a)* bằng cách đếm tất cả các tổ hợp buộc $$2$$ cặp đầu dây giữa $$A, B, C, D$$ và $$E$$. Tuy nhiên, để tránh nhàm chán, ta sẽ lập luận khác đi, như sau. Để ý rằng, với mọi cách buộc $$2$$ cặp đầu dây ở phía còn lại của nắm tay, sẽ có đúng một đầu tự do (không bị buộc); trong đó cách buộc duy nhất khiến cho có một đoạn dây không được buộc với bất kỳ đoạn nào khác là đầu tự do là $$E$$. Vì xác suất để đầu $$E$$ là tự do bằng $$\frac{1}{5}$$ nên đáp số là $$\frac{1}{5}$$.
