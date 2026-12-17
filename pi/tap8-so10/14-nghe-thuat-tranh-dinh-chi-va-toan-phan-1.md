---
layout: pi_article
issue_slug: "tap8-so10"
section: "Vui cùng Pi"
title: "Nghệ thuật tranh đinh chỉ và Toán — Phần I: Tranh đinh chỉ với các phép toán đơn giản"
author: "Hoàng Thị Hà My"
pages: "58–61"
lang: vi
permalink: /pi/tap8-so10/nghe-thuat-tranh-dinh-chi-va-toan-phan-1/
---

*Hoàng Thị Hà My (Trường Đại học Quảng Nam)*

Tranh đinh chỉ do Mary Everest Boole phát minh vào cuối thế kỷ 19 nhằm làm cho các ý tưởng toán học dễ tiếp cận hơn với trẻ em. Nó đã được phổ biến như một nghề thủ công mỹ nghệ vào cuối những năm 1960 thông qua các bộ dụng cụ và sách hướng dẫn cách làm. Gần đây, bộ môn nghệ thuật này dần phổ biến ở Việt Nam, các tác phẩm sẽ được tạo nên từ đinh và chỉ.

Trong phần đầu này, chúng ta sẽ thực hành trên bảng đinh tròn với một số phép toán đơn giản, để cùng nhau khám phá vẻ đẹp của chúng qua nghệ thuật tranh đinh chỉ nhé! Và, bây giờ, các bạn nhỏ hãy chuẩn bị cho mình một không gian yên tĩnh bên những cây đinh và sợi chỉ mỏng nhiều màu sắc, cùng nhau thực hiện những “nhịp điệu toán học” để tạo nên một bức tranh thật mềm mại!

## 1. Phép cộng

Đầu tiên, chúng ta sẽ thực hành với phép toán cộng – một phép toán rất gần gũi và quen thuộc.

Chúng ta đang có một bảng đinh tròn $$96$$ đinh (các bạn có thể đóng nhiều hơn hoặc ít hơn $$96$$ đinh đều được, tuy nhiên, khoảng cách giữa các đinh đảm bảo từ $$0{,}5\text{ cm} - 0{,}7\text{ cm}$$ thì bức tranh sẽ “mịn” và đẹp hơn).

Bây giờ, chúng ta sẽ thực hiện phép cộng trên bảng đinh này. Trước hết, chúng ta sẽ chọn $$1$$ cây đinh (cây nào cũng được, vì là đường tròn nên tất cả các điểm đều đóng vai trò như nhau) để làm điểm xuất phát $$0$$, sự tăng dần của các đinh theo chiều kim đồng hồ sẽ tương ứng với sự tăng dần của số. Đầu tiên, ta thực hiện phép cộng một số với $$35$$ (chẳng hạn) và tiến hành nối chỉ từ số đó tới kết quả của phép cộng.

| Phép tính | Cách nối đinh |
| :--- | :--- |
| $$0 + 35 = 35$$ | Nối $$0$$ với $$35$$ |
| $$1 + 35 = 36$$ | Nối $$1$$ với $$36$$ |
| $$2 + 35 = 37$$ | Nối $$2$$ với $$37$$ |
| $$\dots$$ | $$\dots$$ |
| $$60 + 35 = 95$$ | Nối $$60$$ với $$95$$ |
| $$61 + 35 = 96$$ | Nối $$61$$ với $$0$$ |
| $$62 + 35 = 97$$ | Nối $$62$$ với $$1$$ |

Như vậy, ta có những cặp “tịnh tiến” $$(0, 35) - (1, 36) - (2, 37) - (3, 40) - \dots - (60, 95) - (61, 0) - (62, 1) - \dots - (95, 34)$$, mỗi cặp sẽ tương ứng với một đoạn thẳng nối hai đầu đinh. Trước khi đọc phần tiếp theo, các bạn thử nhắm mắt tưởng tượng trên bảng đinh tròn mình sẽ làm thế nào để tạo nên những đoạn thẳng như vậy, một cách liên tục bằng một sợi chỉ duy nhất?

Bắt đầu sợi chỉ ở $$0$$ – nối tới $$35$$ (đoạn $$0 - 35$$), đi tiếp tới $$36$$, nối về $$1$$ (đoạn $$1 - 36$$), đi tiếp tới $$2$$, nối đến $$37$$ (đoạn $$2 - 37$$), ..., cứ nhịp nhàng như vậy (vòng đinh – nối tới – đi tiếp – nối về – đi tiếp – nối tới – đi tiếp – nối về...) cho đến hết một vòng tròn đinh. Các bạn có nhận ra “nhịp điệu” mình đang đi không? Đến đây, chắc hẳn là các bạn đã đoán được hình chúng ta nhận được rồi đúng không?

![Tranh đinh chỉ phép cộng với 35 trên bảng 96 đinh](/public/pi/tap8-so10/figures/fig19-tranh-dinh-chi-phep-cong.svg)

*Hình 2. Mô phỏng phép cộng với 35.*

Các bạn thử quan sát xem làm thế nào để phát hiện lỗi sai khi thực hiện? Và chúng ta muốn tạo hình tròn bên ngoài hình tròn cũ (bán kính lớn hơn, xa tâm hơn) thì sẽ thực hiện phép cộng với bao nhiêu?

Ta sẽ nhận thấy rằng nếu ta cộng với những số khác nhau và nối chỉ đúng thì sẽ tạo nên những đường tròn có đường kính khác nhau và nếu cộng với số càng lớn thì vòng tròn càng gần tâm.

*Hướng dẫn thêm:* Với những bạn nhỏ, chưa đóng đinh được hoặc với các bạn không sẵn bảng gỗ và đinh thì chúng ta có thể thực hành trên các tấm xốp, kim to và sợi len nhỏ, sản phẩm nhận được cũng rất dễ thương nhé!

## 2. Bảng cửu chương

Bây giờ ta có bảng đinh tròn $$60$$ đinh, chúng ta sẽ bắt đầu với bảng cửu chương $$2$$. Ta cũng sẽ chọn một điểm cố định làm điểm $$0$$, ta có:

$$0 \times 2 = 0$$
$$1 \times 2 = 2$$
$$2 \times 2 = 4$$
$$\dots$$

Ta cũng sẽ nối chỉ từ $$1$$ số tới kết quả của phép nhân số đó với $$2$$ như sau: bắt đầu sợi chỉ ở điểm $$0$$, đi chỉ vòng ngoài đến $$1$$, đi chỉ vòng trong đến $$2$$ ($$1 \times 2 = 2$$), đi chỉ vòng trong đến $$4$$ ($$2 \times 2 = 4$$), đi chỉ vòng ngoài đến $$3$$, đi chỉ vòng trong đến $$6$$ ($$3 \times 2 = 6$$), đi chỉ vòng ngoài đến $$4$$, đi chỉ vòng trong đến $$8$$ ($$4 \times 2 = 8$$), .... Giữ “nhịp điệu” đó cho đến hết vòng tròn. Các bạn có nhận ra hình tạo được không?

![Tranh đinh chỉ bảng cửu chương 2 trên bảng 60 đinh](/public/pi/tap8-so10/figures/fig20-tranh-dinh-chi-cardioid.svg)

*Hình 5. Mô phỏng bảng cửu chương 2 trên bảng 60 đinh (đường hình tim – cardioid).*

Các bạn có nhận ra vị trí điểm xuất phát và vị trí của đầu tim đối xứng nhau không? Vì vậy, ta có thể chọn điểm xuất phát phù hợp với vị trí đầu tim mà ta muốn.

Thực hiện tương tự như vậy với bảng cửu chương $$3$$, ta có $$2$$ đầu tim. Thật kỳ diệu!

Các bạn có thể dự đoán hình nhận được với bảng cửu chương $$4, 5, \dots$$?

## 3. Phân số

Khi biểu diễn phân số $$\dfrac{a}{b}$$ trên trục số thì $$b$$ là số phần bằng nhau trên mỗi đoạn thẳng đơn vị (cách chia) và $$a$$ là số phần ta sẽ lấy (cách lấy).

Chẳng hạn, biểu diễn phân số $$\dfrac{3}{4}$$ trên trục số như sau:

![Biểu diễn phân số 3/4 trên trục số](/public/pi/tap8-so10/figures/fig21-truc-so-phan-so-3-4.svg)

*Hình 7. Biểu diễn phân số $$\frac{3}{4}$$ trên trục số.*

Trong phần này ta sẽ xét những phân số có dạng $$\dfrac{n}{n + 1}$$, trong đó $$n$$ là một số tự nhiên tùy ý và ta xem mỗi đường tròn là một trục số được cuộn lại. Bây giờ ta sẽ xem điều thú vị cùng với những sợi chỉ và phân số nhé!

Chẳng hạn, ta xét phân số $$\dfrac{3}{4}$$, như vậy $$4$$ là cách chia và $$3$$ là cách lấy trên mỗi khoảng đơn vị, để thực hiện việc biểu diễn ta sẽ chọn bảng đinh có số đinh chia hết cho $$4$$. Với bảng đinh tròn gồm $$64$$ đinh ($$64$$ chia hết cho $$4$$) – ta sẽ chia đường tròn thành $$16$$ cung bằng nhau.

Ta có các cung tròn $$(0 - 4), (4 - 8), (8 - 12), \dots$$ Đầu tiên, ta sẽ chọn $$1$$ điểm xuất phát cách điểm đầu tiên (điểm $$0$$) của cung $$(0 - 4)$$ một khoảng tùy ý, chẳng hạn là điểm $$59$$, nối đến $$0$$, đi sợi chỉ vòng ngoài lùi lại $$60$$. Ta sẽ thực hiện lấy $$3$$ phần của cung $$(0 - 4)$$ bằng cách nối $$60 - 1; 61 - 2; 62 - 3$$; bỏ $$4$$. Tiếp tục lấy $$3$$ phần của cung $$(4 - 8)$$ bằng cách nối $$63 - 5; 0 - 6; 1 - 7$$; bỏ $$8$$. Cứ giữ “nhịp điệu” như vậy cho đến hết, tạo hình nhận được sẽ là một đường xoắn ốc.

Tương tự trên bảng gồm $$96$$ đinh ta biểu diễn phân số $$\dfrac{7}{8}$$. Cũng trên bảng $$96$$ đinh ta biểu diễn phân số $$\dfrac{5}{6}$$.

*Như vậy, trong suốt phần đầu này, ta đã thực hành trên bảng đinh tròn với một số phép toán đơn giản, từ đường tròn đã cho tạo ra nhiều đường tròn có đường kính khác nhau, hình trái tim, hình xoắn ốc.*

### Tài liệu tham khảo

[1] Rebecca Rapoport and J.A. Yoder. *Math games lab for kid*. First published in the United States of America in 2017 by Quarry Books.

[2] Wikipedia, `https://en.wikipedia.org/wiki/String_art`

[3] `https://momath.org/mathmonday/math-monday-12-card-star-puzzle/math-monday-beginning-of-a-string/`
