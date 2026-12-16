---
layout: pi_article
issue_slug: "tap8-so06"
section: "Toán học và Cuộc sống"
title: "Charles Steinmetz: Số phức và mạch điện xoay chiều"
author: "Nguyễn Hoàng Vũ"
pages: "2–9"
lang: vi
permalink: /pi/tap8-so06/charles-steinmetz-so-phuc-va-mach-dien-xoay-chieu/
---

*Nguyễn Hoàng Vũ (Hà Nội)*

Mạch điện xoay chiều là một nội dung quan trọng trong môn vật lý ở bậc phổ thông cũng như trong bộ môn kỹ thuật điện. Trong bài viết này, chúng ta hãy cùng tìm hiểu về quá trình hình thành cơ sở lý thuyết và ứng dụng của số phức trong lĩnh vực này.

## 1. Mở đầu

Sinh năm 1865 ở Breslau (nay là Wrocław, Ba Lan), Carl August Rudolph Steinmetz theo học ở Đại học Breslau với thành tích xuất sắc trong các môn học về toán và hóa học. Trong thời gian này, ông cũng tham gia vào một số hoạt động của đảng Xã hội, một tổ chức bị chính quyền Đức lúc đó để ý đến. Lo ngại về việc bị bắt, Steinmetz trốn sang Mỹ vào năm 1888. Nhân viên hải quan không muốn cho ông nhập cảnh vì thấy ông có chiều cao thấp bé (chỉ khoảng $$1{,}2\text{ m}$$). May thay, một người bạn đi cùng giải thích rằng trí tuệ của Steinmetz có thể sẽ giúp ích cho nước Mỹ nên cuối cùng ông cũng được nhập cư. Sau đó một thời gian, Steinmetz bắt đầu làm việc ở Eickemeyer & Osterheld, một công ty ở Yonkers, New York. Tại đây, ông đã tiến hành các nghiên cứu về ảnh hưởng của từ thông biến thiên theo dạng sin đến công suất bị mất đi trong các vật liệu từ tính. Công thức ông đưa ra cho vấn đề này ngày nay được biết đến với tên gọi *phương trình Steinmetz*.

Cũng trong giai đoạn này, General Electric được thành lập vào năm 1889 và trở thành công ty hàng đầu liên quan đến lĩnh vực điện năng và thiết bị điện ở Mỹ. Khi biết đến các nghiên cứu của Steinmetz, General Electric đã mua lại Eickemeyer & Osterheld vào năm 1892. Các bằng sáng chế của Steinmetz được chuyển giao cho General Electric và bản thân ông cũng bắt đầu làm việc ở đây.

Năm 1894, Steinmetz chuyển đến trụ sở của General Electric ở Schenectady, New York. Trong suốt vài thập kỷ làm việc tại đây, Steinmetz đã có nhiều đóng góp cho lĩnh vực kỹ thuật điện, trong đó nổi bật nhất chính là việc ứng dụng số phức vào việc giải các mạch điện xoay chiều.

## 2. Phương pháp số phức của Steinmetz

Việc giải các phương trình toán liên quan đến mạch điện gồm nhiều thành phần như điện trở, cuộn cảm và tụ điện là vấn đề được nhiều nhà toán học cuối thế kỷ 19 quan tâm. Năm 1869, Maxwell đã tiến hành giải phương trình mạch điện với giả sử rằng nghiệm của phương trình có dạng hàm điều hòa: $$x = A\cos(\omega t + \varphi)$$. Sau đó, nhiều phương trình vi phân liên quan đến mạch điện đã được nghiên cứu. Các trường hợp có dao động điều hòa thường được biểu diễn theo dạng hàm mũ của số phức dựa trên công thức Euler: $$e^{i\theta} = \cos\theta + i\sin\theta$$. Một trong những nhà toán học đi đầu về việc này là Heaviside. Trong khi các nhà toán học hướng đến giải các phương trình một cách chính xác với các công cụ toán học phức tạp từ lĩnh vực phương trình vi phân thì các kỹ sư điện lại không đủ trình độ để ứng dụng các phương pháp này vào các bài toán thực tế.

Giai đoạn những năm 1880 cũng đánh dấu một sự chuyển đổi quan trọng trong ngành điện. Sau một thời gian đấu tranh kéo dài về việc sử dụng điện một chiều hay xoay chiều (còn được gọi là *"cuộc chiến dòng điện"*), phe điện một chiều, đứng đầu là Edison, đã phải chịu rút lui. Điện xoay chiều, với khả năng truyền tải xa cùng nhiều ưu điểm khác đã trở nên phổ biến. Tuy nhiên, với các kỹ sư điện thì công việc lại trở nên phức tạp hơn. Với dòng điện một chiều, người ta chỉ cần cộng trừ nhân chia các con số có thể đo trực tiếp từ trong mạch và các mạch phức tạp cũng có thể quy về hệ phương trình tuyến tính nhờ định luật Kirchhoff. Còn với mạch xoay chiều, độ lớn của dòng điện thay đổi theo thời gian và các dòng điện hay hiệu điện thế không thể cộng trực tiếp được do chúng có sự khác nhau về pha.

Năm 1885, Blakesley xuất bản một cuốn sách về điện xoay chiều sử dụng phương pháp vectơ giống với cách giải mà chúng ta học ngày nay trong sách giáo khoa. Phương pháp này dựa trên cách mà William Thomson (tức Nam tước Kelvin) và trợ lý Peter Tait của ông mô tả dao động điều hòa dưới dạng hình chiếu của một vectơ quay. Tương ứng với dao động điều hòa $$x = A\cos(\omega t + \varphi)$$, ta có một vectơ quay trên đường tròn bán kính $$A$$ có tâm ở gốc tọa độ. Tại thời điểm $$t = 0$$, vectơ này tạo một góc $$\varphi$$ với phương $$Ox$$. Khi cho nó quay với vận tốc góc $$\omega$$ thì tại thời điểm $$t$$ góc này bằng $$\omega t + \varphi$$. Hình chiếu của vectơ này lên phương nằm ngang luôn có tọa độ bằng với ly độ của dao động điều hòa.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig01-phasor-rotation.svg" alt="Biểu diễn dao động điều hòa bằng hình chiếu của vectơ quay" loading="lazy"/>
  <figcaption>Hình 2. Biểu diễn của dao động điều hòa theo dạng hình chiếu của một vectơ quay.</figcaption>
</figure>

Trong trường hợp có nhiều dao động với cùng tần số, các vectơ đều chuyển động với cùng vận tốc góc nên vị trí tương đối giữa chúng không đổi. Để tổng hợp hai dao động điều hòa cùng tần số ta chỉ cần tìm tổng theo quy tắc hình bình hành của hai vectơ biểu diễn chúng. Với mạch điện xoay chiều $$RLC$$ nối tiếp, hiệu điện thế trên điện trở cùng pha với cường độ dòng điện, hiệu điện thế trên cuộn cảm sớm pha $$\pi/2$$ còn hiệu điện thế trên tụ điện trễ pha $$\pi/2$$ so với cường độ dòng điện. Về mặt độ lớn:

$$U_R = IR, \qquad U_L = IZ_L, \qquad U_C = IZ_C, \qquad Z_L = \omega L, \qquad Z_C = \frac{1}{\omega C}.$$

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig02-rlc-phasor.svg" alt="Giản đồ vectơ mạch điện xoay chiều RLC nối tiếp" loading="lazy"/>
  <figcaption>Hình 4. Phương pháp giản đồ vectơ cho mạch điện xoay chiều RLC nối tiếp.</figcaption>
</figure>

Đột phá xảy ra khi Steinmetz đọc một công bố của Arthur Kennelly về việc sử dụng số phức để tính tổng trở của đoạn mạch. Theo đó các thành phần $$R, L, C$$ của đoạn mạch sẽ có tác dụng cản trở dòng điện tương ứng là $$R$$, $$j\omega L$$ và $$\frac{1}{j\omega C}$$ *(trong kỹ thuật điện, $$i$$ được dùng để biểu diễn dòng điện nên với số phức người ta dùng $$j$$ thay cho $$i$$)*. Khi đó, tổng trở toàn mạch $$RLC$$ mắc nối tiếp là tổng của các số phức này.

Steinmetz tiến thêm một bước và chỉ ra rằng cường độ dòng điện và hiệu điện thế được biểu diễn theo dạng vectơ cũng có thể được biểu diễn bằng số phức $$a + jb$$, trong đó ly độ của dao động điều hòa ứng với phần thực của số phức.

- Với điện trở: $$u_R = Ri$$.
- Với cuộn cảm $$L$$: hiệu điện thế sớm pha $$\pi/2$$ so với dòng điện, tức là quay vectơ biểu diễn một góc $$\pi/2$$ ngược chiều kim đồng hồ — tương ứng với nhân thêm $$j$$ (vì $$j(a + jb) = -b + ja$$):

$$u_L = (j\omega L)i.$$

- Với tụ điện $$C$$: hiệu điện thế trễ pha $$\pi/2$$ so với dòng điện, tức là quay vectơ một góc $$\pi/2$$ theo chiều kim đồng hồ — tương ứng với chia cho $$j$$ (vì $$\frac{a + jb}{j} = b - ja$$):

$$u_C = \frac{1}{j\omega C} i.$$

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig03-complex-rot90.svg" alt="Phép nhân và chia cho đơn vị ảo j tương ứng phép quay 90 độ" loading="lazy"/>
  <figcaption>Hình 5. Nhân với \(j\) quay \(90^\circ\) ngược chiều kim đồng hồ; chia cho \(j\) quay \(90^\circ\) theo chiều kim đồng hồ.</figcaption>
</figure>

Để tiện tính toán, dạng đại số $$a + jb$$ được dùng kết hợp với dạng cực $$r\angle\theta$$ (với $$r = \sqrt{a^2 + b^2}$$, $$\cos\theta = \frac{a}{r}$$, $$\sin\theta = \frac{b}{r}$$). Dạng đại số giúp cộng trừ dễ dàng còn dạng cực giúp nhân chia nhanh chóng:

$$(r_1\angle\theta_1)(r_2\angle\theta_2) = r_1 r_2 \angle(\theta_1 + \theta_2), \qquad \frac{r_1\angle\theta_1}{r_2\angle\theta_2} = \frac{r_1}{r_2}\angle(\theta_1 - \theta_2).$$

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig04-complex-polar.svg" alt="Biểu diễn số phức dạng cực r góc theta" loading="lazy"/>
  <figcaption>Hình 6. Biểu diễn số phức \(z = a + jb\) trong hệ tọa độ cực \((r, \theta)\).</figcaption>
</figure>

**Ví dụ.** Xét mạch điện xoay chiều $$RLC$$ nối tiếp có $$u = 12\cos\!\left(200\pi t + \frac{\pi}{3}\right)\text{ V}$$, với $$R = 30\ \Omega$$, $$L = \frac{300}{\pi}\text{ mH}$$, $$C = \frac{1}{6\pi}\cdot 10^{-3}\text{ F}$$.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig05-rlc-circuit.svg" alt="Sơ đồ mạch điện RLC mắc nối tiếp" loading="lazy"/>
  <figcaption>Hình 7. Mạch điện RLC mắc nối tiếp.</figcaption>
</figure>

Ta tính tổng trở phức như sau:

$$Z = R + j\omega L + \frac{1}{j\omega C} = 30 + j\cdot 200\pi\left(\frac{300}{\pi}\cdot 10^{-3}\right) + \frac{1}{j\cdot 200\pi\cdot \frac{1}{6\pi}\cdot 10^{-3}} = 30 + j60 - j30 = 30 + j30.$$

Hiệu điện thế hai đầu mạch được biểu diễn bởi số phức $$12\angle\frac{\pi}{3}$$. Số phức biểu diễn cường độ dòng điện là:

$$\frac{12\angle\frac{\pi}{3}}{30 + j30} = \frac{12\angle\frac{\pi}{3}}{30\sqrt{2}\angle\frac{\pi}{4}} = \frac{2}{5\sqrt{2}}\angle\frac{\pi}{12}.$$

Cường độ dòng điện tức thời tương ứng là:

$$i = \frac{2}{5\sqrt{2}}\cos\!\left(200\pi t + \frac{\pi}{12}\right)\text{ A}.$$

*(Ghi chú: trong bản in có lỗi đánh máy dấu trừ ở pha $$\frac{\pi}{3} - \frac{\pi}{4} = +\frac{\pi}{12}$$.)*

Việc tính toán với số phức đặc biệt có ưu thế đối với các mạch phức tạp gồm cả nhánh nối tiếp và song song, bởi định luật Kirchhoff vẫn áp dụng được như với mạch điện một chiều, chỉ khác là các biến có dạng phức.

Một vấn đề còn lại là **công suất của mạch điện xoay chiều**. Với dòng điện $$i = I_0\cos(\omega t + \varphi)$$ đi qua điện trở $$R$$, nhiệt lượng tỏa ra trong một chu kỳ $$T = \frac{2\pi}{\omega}$$ là:

$$Q = \int_0^T i^2 R\,dt = \frac{I_0^2 R}{2}T = I^2 RT, \qquad \text{với } I = \frac{I_0}{\sqrt{2}}.$$

Tương tự, với hiệu điện thế hiệu dụng $$U = \frac{U_0}{\sqrt{2}}$$, khi $$i = I_0\cos(\omega t + \theta_1)$$ và $$u = U_0\cos(\omega t + \theta_2)$$, công suất trung bình trong một chu kỳ bằng:

$$P = \frac{1}{T}\int_0^T ui\,dt = \frac{1}{2}U_0 I_0\cos(\theta_2 - \theta_1) = UI\cos(\theta_2 - \theta_1).$$

Ngày nay, **công suất phức** được định nghĩa là tích của hiệu điện thế hiệu dụng phức với số phức liên hợp của cường độ dòng điện hiệu dụng phức:

$$S = \left(\frac{U_0}{\sqrt{2}}\angle\theta_2\right)\left(\frac{I_0}{\sqrt{2}}\angle(-\theta_1)\right) = \frac{1}{2}U_0 I_0\angle(\theta_2 - \theta_1).$$

Phần thực của công suất phức chính là công suất trung bình (công suất tác dụng), còn phần ảo được gọi là **công suất phản kháng** *(reactive power)*, đại diện cho phần năng lượng được cuộn cảm và tụ điện tích tụ rồi trả lại nguồn điện theo chu kỳ.

> **Câu chuyện giữa Steinmetz và Henry Ford:** Có lần các kỹ sư của hãng Ford không khắc phục được sự cố ở một máy phát điện cỡ lớn. Steinmetz được mời đến; ông chỉ yêu cầu một cây bút chì và một quyển sổ, lắng nghe tiếng máy và tính toán liên tục trong hai ngày. Cuối ngày thứ hai, ông leo thang vạch một dấu phấn lên vỏ máy và bảo kỹ sư tháo tấm thép ngay vị trí đó để thay cuộn dây. Máy chạy lại ngay lập tức. Khi nhận hóa đơn $$10\,000$$ dollar, Henry Ford yêu cầu bảng kê chi tiết. Steinmetz trả lời:
> - Đánh dấu bằng phấn trên máy phát: $$1$$ dollar.
> - Biết đánh dấu ở đâu: $$9\,999$$ dollar.
>
> Và Ford lập tức thanh toán hóa đơn.

## 3. Hạnh phúc cuối đời

Trong giai đoạn ở Schenectady, Steinmetz thường đạp xe dọc con phố hoặc ngồi trên thuyền ca-nô trôi dọc sông Mohawk hàng giờ để tính toán trên giấy. Vì sợ di truyền căn bệnh biến dạng cột sống bẩm sinh, ông không lập gia đình mà sống một mình trong ngôi nhà lớn có nhà kính trồng phong lan, dương xỉ, xương rồng.

Sự trống vắng kết thúc khi người trợ lý thân thiết Joseph Hayden kết hôn. Steinmetz mời vợ chồng Hayden về sống chung trong ngôi nhà của mình, nhận Joseph làm con nuôi và chăm sóc ba đứa con của họ — Joe, Midge và Billy — như cháu nội. Ông còn tham gia Ủy ban Giáo dục của Schenectady, góp phần cải thiện bữa ăn học đường, chăm sóc y tế học sinh và phát sách giáo khoa miễn phí.

Vào mùa thu năm 1923, sau chuyến du lịch miền Tây nước Mỹ cùng gia đình Hayden, Steinmetz kiệt sức và qua đời thanh thản vào đêm trước ngày 26 tháng 10 năm 1923, bên cạnh một cuốn sách vật lý.

## 4. Lời kết

Câu chuyện về sự ra đời của phương pháp số phức trong điện xoay chiều cho thấy khi ứng dụng toán học vào các lĩnh vực khác, có những lúc ta cần nhìn nhận vấn đề từ phía những người sử dụng toán học trong thực tiễn: *Liệu có cách nào đơn giản và thuận tiện hơn để giải cùng một bài toán hay không?*

## Tài liệu tham khảo

1. Araujo, A., & Tonidandel, D. (2013). Steinmetz and the Concept of Phasor: A Forgotten Story. *Journal of Control, Automation and Electrical Systems*, 24(3), 388–395.
2. Kirkham, H. (2020). 75 Years of Drift: The Changing Meaning of Phasor [History]. *IEEE Power and Energy Magazine*, 18(1), 76–88.
3. Kline, R. (1983). *Charles P. Steinmetz and The Development of Electrical Engineering Science* (Thesis). University of Wisconsin–Madison.
4. Svoboda, J. A., & Dorf, R. C. (2013). *Introduction to Electric Circuits*. John Wiley & Sons.
