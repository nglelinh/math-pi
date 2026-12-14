---
layout: pi_article
issue_slug: "tap3-so10"
volume: 3
issue: 10
year: 2019
slug: "bieu-dien-the-gioi"
section: "Đường vào Toán học"
title: "Biểu diễn thế giới"
author: "Étienne Ghys (dịch: Nguyễn Hoàng Thạch)"
pages: "42-51"
lang: vi
permalink: /pi/tap3-so10/bieu-dien-the-gioi/
---

Từ xa xưa, ngành bản đồ luôn đồng hành với toán học và không ngừng đặt ra những vấn đề mới. Ban đầu, mục đích chỉ là vẽ ra những tấm bản đồ càng chính xác càng tốt về các vùng đất đã được biết đến (chẳng hạn bản đồ năm 1570 với lục địa tưởng tượng *Terra Australis Incognita*). Ngày nay, bên cạnh việc thể hiện các vùng đất, đã xuất hiện những "thế giới" mới mà chúng ta muốn vẽ lại như không gian mạng hay mạng lưới nơ-ron trong bộ não người.

## Bản đồ là gì?

Bản đồ thế giới của Anaximandros (khoảng năm 550 trước Công nguyên) được coi là một trong những tấm bản đồ thế giới cổ nhất, từng được sử gia Herodotos nhắc đến. Đến thế kỷ 17, tấm *bản đồ vùng Tendre* nổi tiếng lại thể hiện một vùng đất ẩn dụ: vùng đất ái tình.

Một bản đồ là một hình ảnh thể hiện một lục địa, một nước hay một vùng $$X$$ trên một bề mặt $$Y$$ — thường là giấy. Các nhà toán học ký hiệu một bản đồ như sau:

$$f : X \to Y.$$

Điều đó có nghĩa là mỗi điểm $$x$$ của $$X$$ được biểu diễn trong $$Y$$ bởi một điểm $$f(x)$$, gọi là *ảnh* của $$x$$ bởi $$f$$. Đây là một ý tưởng cơ bản xuất hiện ở mọi nơi trong toán học, dưới nhiều tên gọi khác nhau: *ánh xạ*, *hàm*, *phép biến đổi*, *phép biểu diễn*, *phép nhúng*, *phép đồng cấu*, *phép đẳng cự*, v.v.

## Một bản đồ cần có tính chất gì?

Một bản đồ tất nhiên cần phải **trung thực**: trong toán học, tính trung thực được gọi là *tính đơn ánh* (hai điểm khác nhau có hai ảnh khác nhau). Một bản đồ còn cần phải **chính xác**. Ở đây ta tập trung vào khía cạnh bảo toàn khoảng cách. Nếu $$d_X(x_1, x_2)$$ là khoảng cách giữa hai điểm $$x_1, x_2 \in X$$ và $$d_Y(y_1, y_2)$$ là khoảng cách trên tờ giấy $$Y$$, thì với một bản đồ lý tưởng theo tỷ lệ $$k$$ (chẳng hạn $$k = 1/100000$$), ta mong muốn:

$$d_Y(f(x_1), f(x_2)) = k \times d_X(x_1, x_2).$$

## Không có bản đồ lý tưởng

Có thể khẳng định rằng **không có bản đồ châu Âu nào biểu diễn chính xác các khoảng cách**. Để chứng minh điều này, xét bốn thành phố châu Âu: Athens, Madrid, Paris và Oslo với bảng khoảng cách như sau:

| Thành phố | Athens | Madrid | Paris | Oslo |
| :--- | :---: | :---: | :---: | :---: |
| **Athens** | $$0\text{ km}$$ | $$1743\text{ km}$$ | $$2414\text{ km}$$ | $$2612\text{ km}$$ |
| **Madrid** | $$1743\text{ km}$$ | $$0\text{ km}$$ | $$936{,}6\text{ km}$$ | $$2224\text{ km}$$ |
| **Paris** | $$2414\text{ km}$$ | $$936{,}6\text{ km}$$ | $$0\text{ km}$$ | $$1351\text{ km}$$ |
| **Oslo** | $$2612\text{ km}$$ | $$2224\text{ km}$$ | $$1351\text{ km}$$ | $$0\text{ km}$$ |

Hãy thử tạo ra một bản đồ chính xác của châu Âu theo tỷ lệ $$k = 1/10000000$$ ($$1\text{ cm}$$ bằng $$100\text{ km}$$). Đặt Athens tại điểm $$A$$, Madrid tại điểm $$M$$ cách $$A$$ là $$17{,}43\text{ cm}$$. Sau đó điểm Oslo ($$O$$) là giao điểm của đường tròn tâm $$A$$ bán kính $$26{,}12\text{ cm}$$ và đường tròn tâm $$M$$ bán kính $$22{,}24\text{ cm}$$ (có hai giao điểm đối xứng $$O$$ và $$O'$$).

Còn lại Paris: từ khoảng cách tới Oslo và Athens, Paris chỉ có thể ở $$P_1$$ hoặc $$P_1'$$; từ khoảng cách tới Oslo và Madrid, Paris chỉ có thể ở $$P_2$$ hoặc $$P_2'$$; từ khoảng cách tới Athens và Madrid, Paris chỉ có thể ở $$P_3$$ hoặc $$P_3'$$. Rắc rối nằm ở chỗ các vị trí này không trùng nhau! Quả nhiên không thể vẽ được một bản đồ châu Âu chính xác tuyệt đối.

![Các vị trí có thể của Paris trên bản đồ phẳng](/public/pi/tap3-so10/figures/map-europe-4-5.svg)

**Bài tập 1.** *Tồn tại hay không bốn thành phố có thể được biểu diễn trên bản đồ sao cho các khoảng cách được bảo toàn? Liệu có thể xác định tất cả mọi trường hợp như vậy?*

**Bài tập 2.** *Xét $$6$$ số dương $$d_{1,2}, d_{1,3}, d_{1,4}, d_{2,3}, d_{2,4}, d_{3,4}$$. Với điều kiện nào thì tồn tại các điểm $$P_1, P_2, P_3, P_4$$ trên mặt phẳng sao cho $$d(P_i, P_j) = d_{i,j}$$ với mọi cặp đỉnh $$P_i, P_j$$?*

## Làm sao để hạn chế sai số?

Vì không vẽ được bản đồ hoàn hảo, ta đành tìm cách vẽ *gần đúng*. Một cách hình thức, ta nói bản đồ $$f$$ có *độ chính xác $$\varepsilon$$* nếu:

$$d_Y(f(x_1), f(x_2)) \le k \times (1 + \varepsilon) \times d_X(x_1, x_2)$$

và

$$d_X(x_1, x_2) \le \frac{1}{k} \times (1 + \varepsilon) \times d_Y(f(x_1), f(x_2))$$

với mọi cặp điểm $$x_1, x_2 \in X$$. Nếu $$\varepsilon = 0{,}1$$, ta có một bản đồ chính xác đến $$10\%$$. Ta luôn muốn tạo ra những bản đồ có $$\varepsilon$$ càng bé càng tốt. Ngay từ thế kỷ 17, khi Viện Hàn lâm Khoa học Pháp đo lại kinh độ cho bản đồ nước Pháp của Sanson (1679), người ta phát hiện vùng Bretagne bị lệch về phía tây hơn $$100\text{ km}$$, khiến vua Louis XIV phàn nàn rằng các viện sĩ đã thu hẹp lãnh thổ của ngài.

## Định lý và câu hỏi của Milnor

Năm 1969, nhà toán học Mỹ John Milnor viết một bài báo về bản đồ của một vùng đất $$X$$ trên hình cầu $$S$$ lên mặt phẳng $$Y$$.

**Định lý.** *Trong tất cả các bản đồ $$f : X \to Y$$, có ít nhất một bản đồ có độ chính xác lớn nhất.*

Các nhà toán học gọi kết quả dạng này là "Định lý về tính compact". Tuy nhiên, định lý chỉ khẳng định *sự tồn tại* mà không chỉ ra cách tìm bản đồ tối ưu, cũng như không nói về *tính duy nhất* (ngoài việc xoay hay tịnh tiến tờ giấy). Chẳng hạn, với một miền "hình chữ nhật" giữa hai kinh tuyến và hai vĩ tuyến, việc tìm bản đồ tối ưu vẫn là câu hỏi mở.

## Một trường hợp giải được trọn vẹn

Khi $$X$$ là một chỏm cầu (không mất tính tổng quát, giả sử tâm ở Cực Bắc), xét mặt phẳng $$Y$$ tiếp xúc với hình cầu tại Cực Bắc. Mỗi điểm $$x \in X$$ nằm trên một kinh tuyến qua Cực Bắc; ta chọn ảnh $$f(x)$$ trên đường thẳng tiếp xúc với kinh tuyến đó tại Cực Bắc sao cho khoảng cách từ $$f(x)$$ đến Cực Bắc đúng bằng độ dài cung kinh tuyến từ $$x$$ đến Cực Bắc. Cách vẽ này gọi là **phép chiếu phương vị đồng khoảng cách** (trong toán học, ánh xạ ngược của nó liên hệ tới ánh xạ mũ).

![Phép chiếu phương vị đồng khoảng cách tại Cực Bắc](/public/pi/tap3-so10/figures/map-azimuthal-6-7.svg)

**Định lý.** *Phép chiếu phương vị đồng khoảng cách là bản đồ duy nhất của một chỏm cầu có độ chính xác tốt nhất.*

Độ chính xác của phép chiếu này theo góc mở $$\alpha$$ của chỏm cầu là:

$$\varepsilon = \sqrt{\frac{\alpha}{\sin\alpha}} - 1.$$

| Góc $$\alpha$$ | Độ chính xác $$\varepsilon$$ | Vùng tương ứng |
| :---: | :---: | :--- |
| $$23^\circ 26'$$ | $$1{,}4\%$$ | Bắc Cực |
| $$45^\circ$$ | $$5{,}5\%$$ | |
| $$66^\circ 34'$$ | $$12{,}5\%$$ | Phía bắc chí tuyến Bắc |
| $$90^\circ$$ | $$25{,}3\%$$ | Bán cầu Bắc |
| $$113^\circ 26'$$ | $$46{,}9\%$$ | Phía bắc chí tuyến Nam |
| $$135^\circ$$ | $$82{,}5\%$$ | |
| $$156^\circ 34'$$ | $$162\%$$ | Phía bắc Vòng Nam Cực |
| $$179^\circ$$ | $$1238\%$$ | |

Gọi $$u \in (0, 1)$$ là tỷ lệ diện tích của chỏm cầu so với Trái Đất. Milnor chứng minh được $$\varepsilon < \dfrac{2}{3}u + \dfrac{2}{3}u^2$$ khi $$u \le 1/2$$, và đề xuất giả thuyết mở:

**Bài toán (Milnor).** *Cho $$X$$ là một miền lồi nằm trong một bán cầu và gọi $$u$$ là tỷ lệ diện tích của $$X$$ so với Trái Đất. Có thể xây dựng hay không một bản đồ của $$X$$ với độ chính xác $$\dfrac{2}{3}u + \dfrac{2}{3}u^2$$?*

## Những khoảng cách khác và Cartogram

Người ta cũng vẽ bản đồ biểu diễn *thời gian di chuyển* $$T(x_1, x_2)$$, chẳng hạn bản đồ phương vị đồng khoảng cách theo thời gian đi tàu SNCF tính từ Paris, hay bản đồ tương tác của tàu điện ngầm London. Một phương pháp khác là cực tiểu hóa tổng bình phương các sai số $$\sum (d_Y(y_i, y_j) - d_{i,j})^2$$, vốn dễ tính toán hơn bài toán của Milnor rất nhiều.

Cuối cùng là biểu đồ **cartogram**: bản đồ $$f : X \to Y$$ biểu diễn một độ đo $$m(P)$$ (như dân số, thu nhập) của mỗi vùng $$P$$ bằng chính diện tích $$S(f(P)) = m(P)$$. Sự tồn tại của cartogram được đảm bảo bởi hai định lý của **Moser** (cho mật độ khả vi vô hạn $$\omega(x, y)\,dx\,dy$$ trên hình vuông đơn vị) và **Oxtoby–Ulam** (cho độ đo xác suất không có điểm nguyên tử). Vì cartogram không duy nhất, lý thuyết *Vận chuyển tối ưu* (vốn gắn liền với giải thưởng Fields năm 2010 của Cédric Villani) được sử dụng để chọn ra các biểu diễn đẹp và ít biến dạng nhất.
