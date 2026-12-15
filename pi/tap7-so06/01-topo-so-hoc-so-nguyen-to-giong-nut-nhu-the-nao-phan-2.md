---
layout: pi_article
issue_slug: "tap7-so06"
section: "Đường vào Toán học"
title: "Tôpô số học: Số nguyên tố giống nút như thế nào? (Phần II)"
author: "Nguyễn Mạnh Linh (Université Paris-Saclay)"
pages: "2–9"
lang: vi
permalink: /pi/tap7-so06/topo-so-hoc-so-nguyen-to-giong-nut-nhu-the-nao-phan-2/
---

## Lược đồ

Trong hình học đại số, từ ý tưởng tiên phong của Descartes về việc nghiên cứu đối tượng hình học bằng hệ tọa độ và phương trình đa thức, giới toán học dần nhận ra trực giác hình học đôi khi thiếu chặt chẽ ở số chiều cao và chuyển sang dùng đại số giao hoán làm công cụ chính. Grothendieck đã cách mạng hóa hình học đại số bằng định nghĩa **lược đồ** (*scheme*).

Khi bỏ qua phép chia trong một trường, ta thu được khái niệm **vành** (chẳng hạn $$\mathbb{Z}$$ và $$\mathbb{Z}/n\mathbb{Z}$$ là các vành, còn $$\mathbb{N}$$ không phải vì thiếu phép trừ). Với mỗi vành $$R$$, ta xây dựng được một không gian tôpô $$\mathrm{Spec}(R)$$, gọi là **phổ** của $$R$$. Vì bản thân $$\mathrm{Spec}(R)$$ dưới góc nhìn tôpô thuần túy mất nhiều thông tin (chẳng hạn phổ của một trường luôn chỉ có một điểm), người ta làm giàu $$\mathrm{Spec}(R)$$ bằng cấu trúc **bó**, biến $$\mathrm{Spec}(R)$$ thành một lược đồ.

Một cấu xạ $$\mathrm{Spec}(R) \to \mathrm{Spec}(S)$$ được cho bởi một đồng cấu vành theo chiều ngược lại $$f : S \to R$$ (thỏa mãn $$f(x+y) = f(x)+f(y)$$, $$f(xy) = f(x)f(y)$$ và $$f(1)=1$$). Chẳng hạn, phép nhúng $$\mathbb{Z} \to \mathbb{Q}$$ cho cấu xạ $$\mathrm{Spec}(\mathbb{Q}) \to \mathrm{Spec}(\mathbb{Z})$$, ảnh của nó là **điểm tổng quát** của $$\mathrm{Spec}(\mathbb{Z})$$. Với mỗi số nguyên tố $$p$$, phép lấy dư modulo $$p : \mathbb{Z} \to \mathbb{F}_p$$ cho cấu xạ $$\mathrm{Spec}(\mathbb{F}_p) \to \mathrm{Spec}(\mathbb{Z})$$, tương ứng với một **điểm đóng**. Các điểm đóng và điểm tổng quát tạo nên không gian $$\mathrm{Spec}(\mathbb{Z})$$, trong đó tôpô rất thô: điểm tổng quát trù mật trong toàn không gian.

Quay lại với lý thuyết không gian phủ, tôpô ngây thơ trên $$\mathrm{Spec}(\mathbb{F}_p)$$ quá thô để mô phỏng đường tròn $$\mathbb{S}^1$$. Grothendieck khắc phục bằng khái niệm tôpô mới (**tôpô Grothendieck**), đặc biệt là **tôpô étale**. Khi đó, nhóm cơ bản étale của $$\mathrm{Spec}(\mathbb{F}_p)$$ đẳng cấu với $$\widehat{\mathbb{Z}}$$ ("$$\mathbb{Z}$$ mũ"), giải thích vì sao $$\mathrm{Spec}(\mathbb{F}_p)$$ đóng vai trò tương tự đường tròn $$\mathbb{S}^1$$. Phủ étale của $$\mathrm{Spec}(K)$$ đơn giản là $$\mathrm{Spec}(L)$$ với $$L/K$$ là mở rộng trường bậc hữu hạn.

Khái niệm mở rộng trường và mở rộng vành tương ứng bên phía tôpô với **phủ phân nhánh**: một hàm liên tục $$p : Y \to X$$ mà khi bỏ đi một số hữu hạn điểm của $$X$$ (gọi là **điểm rẽ nhánh**) cùng các điểm nằm trên chúng thì ta thu được phủ $$n$$-tờ. Chẳng hạn, với đường cong elliptic $$y^2 = x(x-1)(x-2)$$ trong $$\mathbb{C}^2$$ và phép chiếu $$p(x,y) = x$$ xuống $$\mathbb{C}$$, khi bỏ đi $$0, 1, 2$$ ta có phủ $$2$$-tờ; tại $$0, 1, 2$$ phương trình $$y^2 = 0$$ có nghiệm kép $$y = 0$$, nên chỉ số rẽ nhánh tại $$(0,0), (1,0), (2,0)$$ bằng $$2$$.

## Lý thuyết số đại số

Phủ étale phân nhánh của $$\mathrm{Spec}(\mathbb{Q})$$ có dạng $$\mathrm{Spec}(K)$$ với $$K = \mathbb{Q}(\alpha)$$, trong đó $$\alpha$$ là nghiệm của một đa thức bất khả quy với hệ số hữu tỉ (gọi là **số đại số**; $$K$$ là **trường số**). Những phần tử của $$K$$ là nghiệm của đa thức hệ số nguyên có hệ số bậc cao nhất bằng $$1$$ được gọi là **số nguyên đại số** (chẳng hạn $$\sqrt{2}$$ là nghiệm của $$x^2 - 2$$, hay $$\frac{1+\sqrt{5}}{2}$$ là nghiệm của $$x^2 - x - 1$$). Các số nguyên đại số trong $$K$$ lập thành một vành $$\mathcal{O}$$.

Lý thuyết số đại số ra đời từ nỗ lực chứng minh Định lý lớn Fermat. Với $$x^p + y^p = z^p$$ ($$p$$ nguyên tố lẻ), để phân tích $$z^p - y^p$$ thành nhân tử bậc nhất cần dùng căn bậc $$p$$ phức của $$1$$ là $$\zeta = \cos\left(\frac{2\pi}{p}\right) + i\sin\left(\frac{2\pi}{p}\right)$$, dẫn tới vành $$\mathbb{Z}[\zeta]$$. Tuy nhiên, phân tích duy nhất ra thừa số nguyên tố không còn đúng tổng quát trong $$\mathcal{O}$$.

Ví dụ kinh điển là trường số $$K = \mathbb{Q}(\sqrt{-5})$$ với vành số nguyên đại số $$\mathcal{O} = \mathbb{Z}[\sqrt{-5}]$$. Số $$6$$ có hai phân tích khác nhau:

$$6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}).$$

Định nghĩa chuẩn $$N(a + b\sqrt{-5}) = a^2 + 5b^2$$ thỏa mãn $$N(xy) = N(x)N(y)$$. Ta có $$N(2) = 4, N(3) = 9, N(1 \pm \sqrt{-5}) = 6$$, và không có phần tử nào có chuẩn bằng $$2$$ hoặc $$3$$ (vì $$a^2 + 5b^2 = 2$$ hay $$3$$ vô nghiệm nguyên), nên hai phân tích trên là thực sự khác nhau.

Dù mất phân tích duy nhất của số, $$\mathcal{O}$$ vẫn là một **vành Dedekind**: mọi **số lý tưởng** (*iđêan*) đều phân tích duy nhất thành tích các số lý tưởng nguyên tố. Một số nguyên đại số $$a \in \mathcal{O}$$ sinh ra số lý tưởng chính $$(a)$$. Trong $$\mathbb{Z}[\sqrt{-5}]$$, ta có phân tích duy nhất:

$$(6) = (2)\cdot(3) = \mathfrak{p}_1\mathfrak{p}_2\mathfrak{p}_3\mathfrak{p}_4,$$

trong đó $$\mathfrak{p}_1, \mathfrak{p}_2, \mathfrak{p}_3, \mathfrak{p}_4$$ là các số lý tưởng nguyên tố không chính với chuẩn $$N(\mathfrak{p}_1) = N(\mathfrak{p}_2) = 2$$ và $$N(\mathfrak{p}_3) = N(\mathfrak{p}_4) = 3$$.

Mỗi số nguyên tố $$p \in \mathbb{Z}$$ phân rã trong $$\mathcal{O}$$ thành $$(p) = \mathfrak{p}_1\mathfrak{p}_2\cdots\mathfrak{p}_n$$, tương ứng với các điểm của $$\mathrm{Spec}(\mathcal{O})$$ nằm trên điểm đóng $$\mathrm{Spec}(\mathbb{F}_p)$$ qua cấu xạ $$\mathrm{Spec}(\mathcal{O}) \to \mathrm{Spec}(\mathbb{Z})$$. Nếu có $$\mathfrak{p}_i$$ lặp lại nhiều lần thì xảy ra hiện tượng **rẽ nhánh**, với số lần lặp gọi là **chỉ số rẽ nhánh**. Theo *chặn Minkowski*, với mọi trường số $$K \ne \mathbb{Q}$$ luôn có ít nhất một số nguyên tố $$p$$ rẽ nhánh trong $$\mathcal{O}$$, nghĩa là $$\mathrm{Spec}(\mathbb{Z})$$ đơn liên (không có phủ étale không rẽ nhánh tầm thường ngoài $$\mathbb{Z} \to \mathbb{Z}$$).

## Nút

Để biết $$\mathrm{Spec}(\mathbb{Z})$$ tương ứng với không gian tôpô đơn liên nào, ta xét các **nhóm đồng điều** $$H_n(X)$$ (chênh lệch giữa nhóm $$n$$-chu trình và nhóm $$n$$-biên) và **đối đồng điều** $$H^n(X)$$. Theo **đối ngẫu Poincaré**, nếu $$X$$ là đa tạp đóng, khả định hướng, $$d$$-chiều thì $$H^{d-i}(X)$$ đối ngẫu với $$H^i(X)$$. Với lược đồ $$\mathrm{Spec}(\mathcal{O})$$, **đối đồng điều étale** thỏa mãn **đối ngẫu Artin–Verdier** giữa bậc $$0$$ và bậc $$3$$, cũng như giữa bậc $$1$$ và bậc $$2$$. Điều này gợi ý $$\mathrm{Spec}(\mathcal{O})$$ tương ứng với **đa tạp đóng $$3$$-chiều**, và riêng $$\mathrm{Spec}(\mathbb{Z})$$ (vốn đơn liên) tương ứng với mặt cầu $$\mathbb{S}^3$$ (theo Giả thuyết Poincaré do Perelman chứng minh).

Một số lý tưởng nguyên tố $$\mathfrak{p}$$ trong $$\mathcal{O}$$ cho phép nhúng $$\mathrm{Spec}(\mathbb{F}_{\mathfrak{p}}) \hookrightarrow \mathrm{Spec}(\mathcal{O})$$, tương ứng bên tôpô với phép nhúng $$\mathbb{S}^1 \hookrightarrow M$$ vào đa tạp đóng $$3$$-chiều $$M$$ — đó chính là một **nút** (*knot*) trong $$M$$. Riêng mỗi số nguyên tố $$p$$ ứng với một nút trong $$\mathbb{S}^3$$ (hoặc $$\mathbb{R}^3$$). Để biểu diễn một nút $$K : \mathbb{S}^1 \hookrightarrow \mathbb{R}^3$$, ta dùng **biểu đồ phẳng** với các nét đứt tại giao điểm biểu thị sợi dưới.

![Hình 10: Biểu đồ phẳng của nút tầm thường, nút ba lá, và nút số 8](/public/pi/tap7-so06/figures/fig01-hinh10-nut-phang.svg)

*Hình 10: Biểu đồ phẳng của nút tầm thường, nút ba lá, và nút số 8.*

Hai nút được gọi là **đẳng luân** nếu có thể biến đổi liên tục nút này thành nút kia mà không cắt dây. Theo định lý Gordon–Luecke, hai nút đẳng luân khi và chỉ khi phần bù của chúng trong $$\mathbb{S}^3$$ đồng phôi với nhau.

## Từ điển $$\text{M}^2\text{KR}$$

Từ điển Mazur–Morishita–Kapranov–Reznikov ($$\text{M}^2\text{KR}$$) thiết lập sự tương ứng sâu sắc giữa lý thuyết số và hình học các đa tạp $$3$$-chiều:

- **Số lý tưởng $$\leftrightarrow$$ Liên kết:** Phiên bản tôpô của một số lý tưởng là một **liên kết** (*link* — tập hợp hữu hạn các nút rời nhau trong $$M$$), ví dụ như liên kết Hopf (2 nút) hay vòng Borromean (3 nút).

![Hình 11: Biểu đồ phẳng của liên kết Hopf và vòng Borromean](/public/pi/tap7-so06/figures/fig02-hinh11-hopf-borromean.svg)

*Hình 11: Biểu đồ phẳng của liên kết Hopf và vòng Borromean.*

- **Định lý Alexander:** Mọi đa tạp đóng $$3$$-chiều đều là phủ phân nhánh của $$\mathbb{S}^3$$ rẽ nhánh dọc theo một liên kết, tương ứng với mở rộng trường số $$L/K$$.
- **Số lý tưởng chính $$\leftrightarrow$$ Biên của mặt Seifert:** Một số nguyên đại số $$a \in \mathcal{O}$$ ứng với một mặt compact $$S$$ nhúng trong $$M$$; số lý tưởng chính $$(a)$$ ứng với biên $$\partial S$$, là $$1$$-đối biên (phần tử $$0$$ trong $$H_1(M)$$). Trong $$\mathbb{S}^3$$, mọi liên kết đều là biên của một **mặt Seifert** (ví dụ mặt Seifert của liên kết Hopf là mặt Möbius).

![Hình 12: Mặt Seifert của nút ba lá và của liên kết Hopf (mặt Möbius)](/public/pi/tap7-so06/figures/fig03-hinh12-seifert.svg)

*Hình 12: Mặt Seifert của nút ba lá và của liên kết Hopf (mặt Möbius).*

- **Địa phương hóa tại $$p$$ $$\leftrightarrow$$ Lân cận ống $$V$$:** Việc xét vành các số nguyên $$p$$-adic $$\mathbb{Z}_p$$ và trường $$\mathbb{Q}_p$$ ứng với lấy lân cận ống $$V$$ của nút (một hình xuyến đặc, tương đương đồng luân với $$\mathbb{S}^1$$ như $$\mathrm{Spec}(\mathbb{Z}_p)$$ và $$\mathrm{Spec}(\mathbb{F}_p)$$ tương đương étale). Bỏ nút khỏi $$V$$ cho không gian tương đương đồng luân với mặt xuyến rỗng, có nhóm cơ bản $$\mathbb{Z} \times \mathbb{Z}$$ sinh bởi hai khuyên kinh tuyến và vĩ tuyến.

![Hình 13: Nhóm cơ bản của mặt xuyến được sinh bởi hai khuyên](/public/pi/tap7-so06/figures/fig04-hinh13-torus-pi1.svg)

*Hình 13: Nhóm cơ bản của mặt xuyến được sinh bởi hai khuyên màu xanh và màu đỏ.*

## Thao tác trên biểu đồ phẳng

Hai biểu đồ phẳng biểu diễn hai nút đẳng luân khi và chỉ khi có thể chuyển đổi qua lại bằng một chuỗi hữu hạn các **chuyển động Reidemeister** ($$R0, RI, RII, RIII$$).

![Hình 14: Các chuyển động Reidemeister](/public/pi/tap7-so06/figures/fig05-hinh14-reidemeister.svg)

*Hình 14: Các chuyển động Reidemeister.*

Các đại lượng không đổi qua chuyển động Reidemeister gọi là **bất biến nút**:
- **Bất biến tô màu (3 màu):** Một biểu đồ được gọi là tô được bằng $$3$$ màu nếu mỗi sợi được tô bằng một trong $$3$$ màu sao cho dùng ít nhất $$2$$ màu, và tại mỗi giao điểm, $$3$$ sợi hoặc cùng màu hoặc khác màu đôi một. Nút ba lá tô được bằng $$3$$ màu, trong khi nút tầm thường và nút số $$8$$ thì không; do đó nút ba lá không đẳng luân với nút tầm thường hay nút số $$8$$.
- **Đa thức Alexander:** Cho phép phân biệt nút ba lá trái và ảnh gương của nó là nút ba lá phải. Phiên bản số học tương ứng với lý thuyết Alexander–Fox chính là **lý thuyết Iwasawa**.

![Hình 15: Nút ba lá trái và nút ba lá phải](/public/pi/tap7-so06/figures/fig06-hinh15-trefoil-mirror.svg)

*Hình 15: Nút ba lá trái và nút ba lá phải.*

- **Số liên kết $$\mathrm{lk}(L, K)$$:** Với hai nút định hướng $$L, K$$, tại mỗi giao điểm giữa sợi của $$L$$ và sợi của $$K$$ ta gắn dấu $$+$$ hoặc $$-$$ theo quy tắc bàn tay phải (Hình 16), rồi lấy hiệu số dấu cộng và dấu trừ chia đôi. Chẳng hạn, số liên kết của liên kết Hopf là $$1$$ hoặc $$-1$$ tùy định hướng.

![Hình 16: Quy tắc tính số liên kết](/public/pi/tap7-so06/figures/fig07-hinh16-linking-number.svg)

*Hình 16: Quy tắc tính số liên kết.*

Số liên kết thỏa mãn $$\mathrm{lk}(K, L) = \mathrm{lk}(L, K)$$, tương tự như **ký hiệu Legendre** $$\left(\frac{p}{q}\right)$$ trong luật tương hỗ bậc hai giữa hai số nguyên tố lẻ $$p, q$$:

$$\left(\frac{p}{q}\right) = (-1)^{\frac{(p-1)(q-1)}{4}} \left(\frac{q}{p}\right).$$

Bài toán trung tâm của tôpô số học — xây dựng một tương ứng $$1-1$$ tường minh giữa các số nguyên tố và các nút — vẫn là một câu hỏi mở đầy hấp dẫn, minh chứng cho tư tưởng thống nhất sâu sắc của toán học hiện đại.
