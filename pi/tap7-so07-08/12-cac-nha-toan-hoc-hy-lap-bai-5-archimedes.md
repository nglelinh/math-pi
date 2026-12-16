---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "12-cac-nha-toan-hoc-hy-lap-bai-5-archimedes"
section: "Lịch sử Toán học"
title: "Các nhà Toán học Hy Lạp — Bài 5: Archimedes"
author: "Tạ Duy Phượng"
pages: "47–55"
lang: vi
permalink: /pi/tap7-so07-08/12-cac-nha-toan-hoc-hy-lap-bai-5-archimedes/
---

## 1. Nhập đề và cuộc đời

**Archimedes** (287–212 trước CN) là con trai của nhà thiên văn học Phidias, có quan hệ họ hàng và thân thiết với vua Hieron II xứ Syracuse (Sicily). Từ năm 11 tuổi, ông được vua Hieron II cấp học bổng sang học tập tại trung tâm khoa học Alexandria cùng các học trò của Euclid, và duy trì trao đổi thư từ khoa học suốt đời với Eratosthenes và Conon.

Ngoài danh tiếng là nhà sáng chế cơ khí thiên tài — người chế tạo **bơm xoắn Archimedes** (vít nước bơm tưới ruộng bên sông Nile), **móng thép Archimedes** (cần trục lật thuyền địch), máy bắn đá và hệ thống ròng rọc bảo vệ thành Syracuse trước quân La Mã — Archimedes trước hết là **nhà toán học vĩ đại bậc nhất thời cổ đại**, người tiên phong kết nối nhuần nhuyễn toán học lý thuyết đỉnh cao với các bài toán thực tiễn (đặc biệt là thủy tĩnh học và cơ học).

![Hình cầu nội tiếp hình trụ và phương pháp vét kiệt cầu phương parabol của Archimedes](/public/pi/tap7-so07-08/figures/archimedes-cau-tru-parabol.svg)

## 2. Các tác phẩm chính của Archimedes

Nhờ bản sao Byzantium (thế kỷ X–XI), bản dịch tiếng Latinh năm 1260 và đặc biệt là bản thảo trên giấy da cừu (Palimpsest) do J. L. Heiberg giải mã năm 1906, nhân loại còn lưu giữ được 11 tác phẩm tiêu biểu của ông:

1. *Về hình cầu và hình trụ* (*On the Sphere and Cylinder*, 2 quyển)
2. *Phép đo hình tròn* (*Measurement of a Circle*)
3. *Về hình nón và hình cầu* (*On Conoids and Spheroids*)
4. *Về đường xoắn ốc* (*On Spirals*)
5. *Cân bằng phẳng* (*On Plane Equilibriums*, 2 quyển)
6. *Người tính cát* (*The Sand-Reckoner*)
7. *Cầu phương parabol* (*Quadrature of the Parabola*)
8. *Về vật nổi* (*On Floating Bodies*, 2 quyển)
9. *Sách về các bổ đề* (*Book of Lemmas*)
10. *Bài toán về gia súc* (*The Cattle-Problem*)
11. *Phương pháp* (*The Method*)

## 3. Về hình cầu và hình trụ — Niềm tự hào lớn nhất

Trong tất cả công trình, Archimedes tự hào nhất về cuốn *Về hình cầu và hình trụ*. Trước hết ông nhắc lại các kết quả kinh điển của Eudoxus (thể tích lăng trụ bằng $$3$$ lần thể tích hình chóp cùng đáy và chiều cao; thể tích hình trụ bằng $$3$$ lần thể tích hình nón cùng đáy và chiều cao), rồi chứng minh hai định lý kiệt xuất (sau này được khắc trên bia mộ ông):

- **Diện tích mặt cầu** bằng $$4$$ lần diện tích hình tròn lớn:
  $$S_{\text{cầu}} = 4\pi R^2.$$
- **Hình trụ ngoại tiếp hình cầu** (chiều cao $$h = 2R$$) có thể tích và diện tích toàn phần đều bằng $$\frac{3}{2}$$ lần thể tích và diện tích mặt cầu:
  $$V_{\text{cầu}} = \frac{4}{3}\pi R^3 = \frac{2}{3} V_{\text{trụ}}, \qquad S_{\text{cầu}} = 4\pi R^2 = \frac{2}{3} S_{\text{tp, trụ}} \quad \bigl(S_{\text{tp, trụ}} = 2\pi R^2 + 2\pi R \cdot 2R = 6\pi R^2\bigr).$$

Trong tác phẩm này cũng xuất hiện **Tiên đề Archimedes** (mà ông khiêm tốn gán cho Eudoxus): *với hai đoạn thẳng không bằng nhau, luôn có một bội đủ lớn của đoạn ngắn hơn vượt quá đoạn dài hơn*.

Ở Quyển II (Mệnh đề 4), bài toán cắt hình cầu bằng một mặt phẳng sao cho thể tích hai chỏm cầu có tỉ số $$m : n$$ cho trước dẫn tới phương trình bậc ba cho chiều cao $$h$$ của chỏm cầu:

$$(m + n) h^3 - 3(m + n) R h^2 + 4m R^3 = 0,$$

một bài toán hình học bậc ba nổi tiếng chỉ được giải quyết trọn vẹn bằng đại số hơn một nghìn năm sau tại châu Âu.

## 4. Phép đo hình tròn và Người tính cát

### Phép đo hình tròn
Gồm 3 mệnh đề ngắn gọn nhưng kinh điển:
- **Mệnh đề 1:** Diện tích hình tròn bằng diện tích tam giác vuông có hai cạnh góc vuông là bán kính $$R$$ và chu vi $$2\pi R$$, tức $$S = \frac{1}{2} R \cdot 2\pi R = \pi R^2$$.
- **Mệnh đề 2:** Tỉ số diện tích hình tròn và hình vuông ngoại tiếp rất gần bằng $$11 : 14$$.
- **Mệnh đề 3:** Bằng đa giác đều $$96$$ cạnh nội tiếp và ngoại tiếp, Archimedes chứng minh bất đẳng thức nổi tiếng:
  $$3\frac{10}{71} < \pi < 3\frac{1}{7} \quad \bigl(3{,}140845\dots < \pi < 3{,}142857\dots\bigr).$$

### Người tính cát (*The Sand-Reckoner*)
Để chứng tỏ hệ thống ký hiệu số lớn của mình (đếm theo đơn vị cơ sở $$10^8$$ và dùng quy tắc cộng số mũ $$a^m \cdot a^n = a^{m+n}$$) có thể biểu diễn mọi con số khổng lồ, Archimedes ước lượng số hạt cát lấp đầy vũ trụ hình cầu: với đường kính vũ trụ $$D_{\text{univ}} < 10^{10}$$ stadia và mỗi quả cầu đường kính $$1$$ hạt anh túc chứa không quá $$10^4$$ hạt cát, ông chứng minh số hạt cát trong toàn vũ trụ không vượt quá $$10^{63}$$ (hay trong bản tính ước lượng chặt hơn là $$10^{51}$$ đến $$10^{63}$$).

## 5. Đường xoắn ốc và Cầu phương parabol (Phương pháp vét kiệt)

- **Đường xoắn ốc Archimedes:** Trong tọa độ cực có phương trình $$r = a\theta$$. Archimedes chứng minh diện tích miền quét bởi vòng xoắn đầu tiên ($$0 \le \theta \le 2\pi$$) bằng đúng $$\frac{1}{3}$$ diện tích hình tròn có bán kính bằng bán kính cuối $$r_1 = 2\pi a$$:
  $$S = \frac{1}{3}\pi r_1^2 = \frac{4}{3}\pi^3 a^2.$$
- **Cầu phương parabol:** Để tính diện tích miền giới hạn bởi một cung parabol và dây cung $$AB$$, Archimedes nội tiếp tam giác lớn nhất $$ABC$$ có diện tích $$S$$ (với tiếp tuyến tại $$C$$ song song với $$AB$$), rồi tiếp tục nội tiếp hai tam giác trên hai cung nhỏ $$AC$$ và $$BC$$ (mỗi tam giác có diện tích $$\frac{1}{8}S$$, tổng cộng $$\frac{1}{4}S$$), cứ thế tiếp diễn:
  $$S_n = S\left(1 + \frac{1}{4} + \frac{1}{4^2} + \dots + \frac{1}{4^{n-1}}\right) = \frac{4}{3}S\left(1 - \frac{1}{4^n}\right).$$
  Vì thời cổ đại chưa có khái niệm giới hạn, ông dùng **phương pháp phản chứng kép** (*double reductio ad absurdum* — kỹ thuật cốt lõi của **phương pháp vét kiệt**) để chứng minh diện tích miếng parabol không thể nhỏ hơn cũng không thể lớn hơn $$\frac{4}{3}S$$, do đó phải bằng đúng $$\frac{4}{3}S$$.

## 6. Di sản bất tử trên Huy chương Fields

Phải đến thế kỷ XVII, phương pháp vét kiệt và tư tưởng chia nhỏ vô hạn của Archimedes mới được Newton và Leibniz phát triển thành phép tính vi tích phân hiện đại. Để tôn vinh thiên tài bất diệt của ông, chân dung **Archimedes** được đúc nổi trên mặt chính của **Huy chương Fields** — giải thưởng danh giá nhất của giới toán học — cùng dòng châm ngôn tiếng Latinh:

> *Transire suum pectus mundoque potiri* — *"Hãy vươn ra ngoài giới hạn của bản thân và làm chủ thế giới."*
