---
layout: pi_article
issue_slug: "tap7-so09"
volume: 7
issue: "9"
year: 2023
slug: "thuat-toan-dijkstra-ve-duong-di-ngan-nhat"
section: "Học cùng Pi"
title: "Thuật toán Dijkstra về đường đi ngắn nhất"
author: "Bùi Văn Biên"
pages: "50–53"
lang: vi
permalink: /pi/tap7-so09/thuat-toan-dijkstra-ve-duong-di-ngan-nhat/
---

*Bùi Văn Biên*[^1]

[^1]: Giáo viên Toán tại trường Don Bosco, thành phố Nice, Cộng hòa Pháp.

## Vài nét chung về thuật toán Dijkstra

Lý thuyết đồ thị là một nhánh của Toán học và Tin học nhằm mô hình hóa những vấn đề khác nhau gặp trong cuộc sống bởi những đồ thị. Một trong những vấn đề cổ điển của lý thuyết đồ thị là mô hình hóa mạng lưới đường bộ giữa các thành phố (làng, xã…), đặc biệt hơn một trong những bài toán đặt ra là tối ưu hóa độ dài đường đi, thời gian di chuyển cũng như chi phí di chuyển từ thành phố này tới thành phố khác. Cụ thể hơn là tìm con đường tốt nhất về khía cạnh độ dài, thời gian, chi phí… để di chuyển từ thành phố này tới thành phố khác. Việc tìm con đường tốt nhất nhắc tới trong bài toán tổng quát nêu trên quy về việc tìm đường đi ngắn nhất nối hai đỉnh tương ứng trên một đồ thị.

Để dễ hình dung, ta xét một mạng lưới đường bộ biểu diễn như hình dưới đây được lấy từ Wikipedia.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig31-dijkstra-road.svg" alt="Đồ thị mạng lưới đường bộ giữa các thành phố A đến J" />
</figure>

Một mạng lưới như thế được gọi là một đồ thị. Ở đây những thành phố $$A, B, \dots, J$$ được gọi là các đỉnh của đồ thị. Chúng được nối với nhau bởi những con đường mà ta gọi là các cạnh của đồ thị. Mỗi cạnh được gán với một giá trị mà ta gọi là trọng số của cạnh. Trọng số trong ví dụ này biểu diễn khoảng cách được tính bằng $$\text{km}$$ giữa hai thành phố kết nối với nhau. Bài toán đặt ra là tìm đường đi ngắn nhất từ thành phố $$A$$ tới thành phố $$J$$.

Ta xét một ví dụ khác về mạng lưới đường sắt đô thị của một thành phố như đồ thị dưới đây.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig32-dijkstra-metro.svg" alt="Đồ thị mạng lưới đường sắt đô thị giữa các ga A đến G" />
</figure>

Ở đây các đỉnh $$A, B, \dots, G$$ của đồ thị đại diện cho các ga tàu. Mỗi cạnh của đồ thị thể hiện rằng có tuyến tàu nối giữa hai ga. Trọng số trên mỗi cạnh chính là thời gian di chuyển tính bằng phút từ ga này tới ga kia. Bài toán đặt ra là làm thế nào tìm đường đi nhanh nhất để di chuyển từ ga $$B$$ tới ga $$G$$.

Để giải quyết những bài toán như trên, vào năm 1959, nhà toán học và khoa học máy tính người Hà Lan, E. W. Dijkstra (1930–2022) đã đề xuất một thuật toán cho phép tìm ra đường đi ngắn nhất từ một đỉnh cụ thể (gọi là đỉnh xuất phát) tới một đỉnh bất kỳ khác (gọi là đỉnh kết thúc) trong một đồ thị mà tất cả các trọng số đều dương. Thuật toán bắt đầu bằng cách gán trọng số bằng $$0$$ cho đỉnh xuất phát và bằng vô cùng cho các đỉnh còn lại. Quy trình xử lý của thuật toán là kiểm tra tất cả các đỉnh, chọn ra đỉnh có độ dài của đường đi là nhỏ nhất kể từ đỉnh xuất phát và cập nhật trọng số cho các đỉnh kề với đỉnh được chọn. Quy trình trên được lặp lại liên tiếp và dừng lại khi đỉnh kết thúc được chọn hoặc khi không còn đỉnh nào để chọn. Khi thuật toán dừng, ta thu được đường đi ngắn nhất giữa đỉnh xuất phát và đỉnh kết thúc.

## Thuật toán Dijkstra dưới dạng bảng

Để hiểu rõ hơn về thuật toán Dijkstra, trong mục này ta sẽ tập trung giải quyết bài toán tìm đường đi ngắn nhất nối các thành phố biểu diễn bởi các đỉnh $$A$$ và $$J$$ của đồ thị mạng lưới đường bộ ở trên.

Thuật toán Dijkstra được tiến hành như sau.

**Bước 1:** *Khởi đầu.* Ta dựng một bảng gồm các cột tương ứng với các đỉnh của đồ thị. Vì ta xuất phát từ đỉnh $$A$$ nên ta gán cho nó trọng số bằng $$0$$ còn các đỉnh còn lại trọng số bằng vô cùng. Ta điền $$0_A$$ vào cột tương ứng với đỉnh $$A$$ và $$\infty$$ vào các cột còn lại. Điều này có nghĩa là ở bước 1, xuất phát từ $$A$$ ta có thể đi tới $$A$$ mất $$0\text{ km}$$ và ta chưa đi tới những đỉnh khác.

| Đỉnh được chọn | $$A$$ | $$B$$ | $$C$$ | $$D$$ | $$E$$ | $$F$$ | $$G$$ | $$H$$ | $$I$$ | $$J$$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Xuất phát | $$0_A$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ |

**Bước 2:** *Chọn đỉnh đầu tiên và cập nhật trọng số cho các đỉnh còn lại.* Ta chọn giá trị nhỏ nhất ở hàng cuối cùng trong bảng vẽ ở bước 1. Ở đây giá trị nhỏ nhất là $$0_A$$ tương ứng với đường đi từ $$A$$ tới chính nó với khoảng cách là $$0\text{ km}$$.

- Đóng khung giá trị nhỏ nhất được chọn: $$[0_A]$$.
- Trong cột *Đỉnh được chọn* ta ghi đỉnh được chọn cũng như khoảng cách tương ứng: $$A(0)$$.
- Ta xóa tất cả các ô nằm ngay phía dưới ô được đóng khung. Điều này có nghĩa là xuất phát từ $$A$$ ta đã tìm ra đường đi ngắn nhất tới $$A$$ và không cần tìm thêm những đường đi khác nữa.

Dựa vào đồ thị ta thấy rằng, từ đỉnh $$A$$ ta có thể di chuyển tới các đỉnh $$B, C$$ và $$E$$ với các khoảng cách tương ứng là $$85\text{ km}$$, $$217\text{ km}$$ và $$173\text{ km}$$. So với những trọng số vô cùng đã gán ở bước 1, những giá trị mới nhỏ hơn, nên ở dòng thứ 3 của bảng ta ghi $$85_A, 217_A$$ và $$173_A$$ thay vì $$\infty$$. Chỉ số $$A$$ ở dưới muốn nói rằng ta di chuyển từ đỉnh $$A$$.

| Đỉnh được chọn | $$A$$ | $$B$$ | $$C$$ | $$D$$ | $$E$$ | $$F$$ | $$G$$ | $$H$$ | $$I$$ | $$J$$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Xuất phát | $$[0_A]$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ |
| $$A(0)$$ | | $$85_A$$ | $$217_A$$ | $$\infty$$ | $$173_A$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ |

**Bước 3:** *Chọn đỉnh thứ hai và cập nhật trọng số cho các đỉnh còn lại.* Giá trị nhỏ nhất ở hàng cuối là $$85_A$$ (đỉnh $$B$$). Ta đóng khung $$[85_A]$$, ghi $$B(85)$$ vào cột *Đỉnh được chọn* và xóa các ô bên dưới cột $$B$$. Từ $$B$$ ta chỉ có thể di chuyển tới $$F$$ với khoảng cách $$80\text{ km}$$, cho độ dài từ $$A$$ tới $$F$$ là $$85 + 80 = 165\text{ km}$$. Ta cập nhật $$165_B$$ cho đỉnh $$F$$.

**Bước 4:** *Chọn đỉnh thứ ba và cập nhật trọng số cho các đỉnh còn lại.* Đỉnh thứ ba có trọng số nhỏ nhất là $$F$$ với $$165_B$$. Từ $$F$$ chỉ có thể di chuyển tới $$I$$ với khoảng cách $$250\text{ km}$$, cho tổng độ dài $$165 + 250 = 415\text{ km}$$. Ta cập nhật $$415_F$$ cho đỉnh $$I$$.

**Bước 5 đến kết thúc:** Lặp lại quá trình trên cho tới khi đỉnh kết thúc được chọn hoặc không còn đỉnh nào để chọn:

- **Hàng 5:** Chọn đỉnh $$E$$, đóng khung $$[173_A]$$ và xóa các ô phía dưới.
- **Hàng 6:** Ghi $$E(173)$$. Từ $$E$$ đi tới $$J$$ mất $$502\text{ km}$$, cập nhật $$173 + 502 = 675_E$$ cho đỉnh $$J$$. Tiếp theo chọn đỉnh $$C$$, đóng khung $$[217_A]$$.
- **Hàng 7:** Ghi $$C(217)$$. Từ $$C$$ đi tới $$G$$ ($$186\text{ km}$$) và $$H$$ ($$103\text{ km}$$), cập nhật $$217 + 186 = 403_C$$ cho $$G$$ và $$217 + 103 = 320_C$$ cho $$H$$. Tiếp theo chọn đỉnh $$H$$, đóng khung $$[320_C]$$.
- **Hàng 8:** Ghi $$H(320)$$. Từ $$H$$ đi tới $$D$$ ($$183\text{ km}$$) và $$J$$ ($$167\text{ km}$$), cập nhật $$320 + 183 = 503_H$$ cho $$D$$ và $$320 + 167 = 487_H$$ (nhỏ hơn $$675_E$$) cho $$J$$. Tiếp theo chọn đỉnh $$G$$, đóng khung $$[403_C]$$.
- **Hàng 9:** Ghi $$G(403)$$. Không có đường đi nào từ $$G$$ tới các đỉnh chưa bị loại nên các giá trị giữ nguyên. Chọn đỉnh $$I$$, đóng khung $$[415_F]$$.
- **Hàng 10:** Ghi $$I(415)$$. Không có đường đi từ $$I$$ tới $$D$$; với $$J$$ thì $$415 + 84 = 499\text{ km} > 487\text{ km}$$ nên giữ nguyên $$487_H$$. Chọn đỉnh $$J$$, đóng khung $$[487_H]$$.
- **Hàng 11:** Ghi $$J(487)$$. Thuật toán kết thúc vì mục đích của ta là di chuyển từ $$A$$ tới $$J$$. Ta được đường đi ngắn nhất có độ dài $$487\text{ km}$$.

Ta thu được bảng cuối cùng như sau:

| Đỉnh được chọn | $$A$$ | $$B$$ | $$C$$ | $$D$$ | $$E$$ | $$F$$ | $$G$$ | $$H$$ | $$I$$ | $$J$$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Xuất phát | $$[0_A]$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ |
| $$A(0)$$ | | $$[85_A]$$ | $$217_A$$ | $$\infty$$ | $$173_A$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ |
| $$B(85)$$ | | | $$217_A$$ | $$\infty$$ | $$173_A$$ | $$[165_B]$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ | $$\infty$$ |
| $$F(165)$$ | | | $$217_A$$ | $$\infty$$ | $$[173_A]$$ | | $$\infty$$ | $$\infty$$ | $$415_F$$ | $$\infty$$ |
| $$E(173)$$ | | | $$[217_A]$$ | $$\infty$$ | | | $$\infty$$ | $$\infty$$ | $$415_F$$ | $$675_E$$ |
| $$C(217)$$ | | | | $$\infty$$ | | | $$403_C$$ | $$[320_C]$$ | $$415_F$$ | $$675_E$$ |
| $$H(320)$$ | | | | $$503_H$$ | | | $$[403_C]$$ | | $$415_F$$ | $$487_H$$ |
| $$G(403)$$ | | | | $$503_H$$ | | | | | $$[415_F]$$ | $$487_H$$ |
| $$I(415)$$ | | | | $$503_H$$ | | | | | | $$[487_H]$$ |
| $$J(487)$$ | | | | | | | | | | |

**Bước 6:** *Kết luận.* Dựa vào bảng trên ta kết luận rằng đường đi ngắn nhất xuất phát từ thành phố $$A$$ tới thành phố $$J$$ dài $$487\text{ km}$$. Để dựng lại con đường đó, ta đọc các đỉnh theo chiều ngược lại từ $$J$$ tới $$A$$:

- Xuất phát từ đỉnh $$J$$, giá trị đóng khung là $$[487_H]$$, ta chọn chỉ số $$H$$ là đỉnh tiếp theo.
- Ở cột chứa đỉnh $$H$$, giá trị đóng khung là $$[320_C]$$, ta chọn $$C$$ là đỉnh tiếp theo.
- Ở cột chứa đỉnh $$C$$, giá trị đóng khung là $$[217_A]$$, ta chọn $$A$$ là đỉnh tiếp theo và cũng là đỉnh cuối cùng.

Đọc từ dưới lên trên, ta được đường đi ngắn nhất cần tìm là $$A - C - H - J$$ có độ dài là $$487\text{ km}$$.

## Một số bài tập áp dụng

**Bài 1:** Đồ thị dưới đây biểu diễn bản đồ của một thành phố. Đỉnh $$A$$ đại diện cho vị trí của trung tâm kỹ thuật, các đỉnh còn lại đại diện cho vị trí của các vườn hoa công cộng. Hai vườn hoa công cộng được nối với nhau bởi một cạnh trên đồ thị khi có đường đi từ vườn hoa này tới vườn hoa kia. Trọng số trên mỗi cạnh là số đèn tín hiệu giao thông nằm trên con đường đó. Bằng cách sử dụng thuật toán Dijkstra, hãy tìm một đường đi từ $$A$$ tới $$G$$ chứa ít đèn tín hiệu giao thông nhất.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig33-dijkstra-ex1.svg" alt="Đồ thị bài tập 1 về đường đi qua ít đèn tín hiệu nhất từ A tới G" />
</figure>

**Bài 2:** Một thành phố lớn đưa vào sử dụng hệ thống cho thuê xe đạp tự phục vụ. Người thuê có thể lấy xe tại một điểm và trả xe tại một điểm bất kỳ trong hệ thống. Thành phố lắp đặt bảy điểm thuê xe biểu diễn như đồ thị hình dưới. Mỗi cạnh của đồ thị thể hiện rằng có một đường đi từ trạm dừng này tới trạm dừng khác. Trọng số trên mỗi cạnh thể hiện thời gian di chuyển tính bằng phút. Bằng cách sử dụng thuật toán Dijkstra, hãy tìm một đường đi nhanh nhất từ $$A$$ tới $$G$$.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig34-dijkstra-ex2.svg" alt="Đồ thị bài tập 2 về hệ thống cho thuê xe đạp tự phục vụ từ A tới G" />
</figure>

## Nguồn tham khảo

1. Algorithme de Dijkstra – Wikipédia (`wikipedia.org`).
2. Graphes – Trajet minimal – Bac ES Polynésie française 2008 – `Maths-cours.fr`.
3. Graphes – Algorithme de Dijkstra – Bac ES Métropole 2009 – `Maths-cours.fr`.
