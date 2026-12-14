---
layout: pi_article
issue_slug: "tap5-so05"
volume: 5
issue: "5"
year: 2021
slug: "ba-duong-conic-voi-toan-pho-thong"
section: "Diễn đàn Dạy và Học Toán"
title: "Ba đường conic với toán phổ thông"
author: "Trần Cường"
pages: "47–52"
lang: vi
permalink: /pi/tap5-so05/ba-duong-conic-voi-toan-pho-thong/
---

*Trần Cường (Trường Đại học Sư phạm Hà Nội).*

Ba đường conic là một chủ đề kinh điển trong toán học sơ cấp. Những hiểu biết cơ bản về chủ đề này là một yêu cầu bắt buộc đối với người giáo viên, để có một cái nhìn toàn diện, sâu sắc về các đường cong được dạy ở phổ thông.

Đã từng xuất hiện một cách có hệ thống trong Chương trình thí điểm phân ban (ban A) năm 1997, được giảm tải (chỉ còn ellipse trong Bộ SGK cơ bản, còn ellipse và hyperbola ở Bộ SGK nâng cao) ở chương trình 2006 và nay được đưa trở lại trong Chương trình Toán phổ thông 2018 [1, pp. 84 & pp. 88] với hai chủ đề:

- Ba đường conic trong mặt phẳng tọa độ và ứng dụng,
- Ba đường conic và ứng dụng (chuyên đề lớp 10).

Bài viết này chọn lọc giới thiệu một số vấn đề trang bị, thú vị về ba đường conic từ các tài liệu chuyên khảo như [4, 5, 6, 7, 8] hay sách [3], nhằm giúp các bạn yêu toán nói chung, các thầy cô giáo phổ thông nói riêng, nắm được một cách tổng thể, có hệ thống về các kiến thức cơ bản liên quan đến ba đường conic, mà Chương trình Toán phổ thông không có điều kiện làm rõ.

### 1. Nghĩa của conic

#### 1.1. Conic là gì?

Từ *conic* có gốc tiếng Hy Lạp cổ mang nghĩa là *hình nón*, vì conic là đường cong sinh ra từ mặt nón. Giả sử nón tròn xoay $$\mathcal{N}$$ có đỉnh $$J$$, đường sinh $$l$$, trục $$\Delta$$, gọi mặt phẳng sinh giao tuyến là $$(P)$$, bản thân giao tuyến được đặt tên là $$\mathcal{C}$$.

**Định nghĩa 1.1.** *Conic là giao tuyến của một mặt nón tròn xoay với một mặt phẳng* (Hình 2).
- Nếu $$(P)$$ đi qua $$J$$, $$\mathcal{C}$$ suy biến thành:
  - một điểm (chính điểm $$J$$) nếu điểm chung này là duy nhất;
  - một đường thẳng nếu $$(P)$$ tiếp xúc với $$\mathcal{N}$$;
  - một cặp đường thẳng cắt nhau tại $$J$$ nếu ngoài $$J$$, còn có ít nhất 2 điểm chung phân biệt khác không được sắp thẳng hàng với nó;
- Nếu $$(P)$$ không đi qua $$J$$:
  - mà lại tồn tại một đường sinh $$D$$ để $$D \parallel (P)$$ thì $$\mathcal{C}$$ được gọi là đường *parabola*;
  - nếu không: khi $$(P)$$ chỉ gặp được một trong hai nửa của nón, $$\mathcal{C}$$ được gọi là đường *ellipse* (đặc biệt ở vị trí $$(P) \perp \Delta$$, $$\mathcal{C}$$ là đường tròn); khi $$(P)$$ gặp được cả hai nửa nón, được gọi là *hyperbola*.

![Hình 2: Thiết diện conic](/public/pi/tap5-so05/figures/fig12-conic-sections.svg)

Ba tên riêng *ellipse*, *hyperbola*, *parabola* cũng mang nguyên nét nghĩa từ nguồn gốc của chúng. Cũng như hầu hết các thuật ngữ khoa học khác, ba danh từ này đã được phiên âm từ tiếng Hy Lạp cổ, qua tiếng Latin tới các ngôn ngữ phổ biến ngày nay (tiếng Anh, Pháp).

Từ gốc Hy Lạp (phiên âm thành *elleipsis*) gắn với nghĩa *"a falling short, deficit"*, hàm ý "cắt ngắn, cắt hụt" vì chỉ loại thiết diện ở góc độ này có khả năng cắt được một nửa nón ra một phần "cụt", giới nội.

Gốc của *"huper"* có nghĩa là lên trên, còn gốc của từ *"ballein"* là "ném", chỉ mặt cắt tạo ra hyperbola trên nón mới "ném" được một đường cắt lên cả nửa trên của nón!

Gốc Hy Lạp của từ *parabola* được cho có hàm ý "đối chiếu, so sánh", chung với từ *parallel*, parabola chỉ sinh ra trên mặt phẳng *song song với đường sinh* của nón.

Tới Việt Nam, tác giả Hoàng Xuân Hãn, trong [2], khi đặt các danh từ cho Conic đã chọn *phương sách* phiên âm cho cả ba từ Conique, Parabole và Hyperbole, chỉ từ ellipse được chuyển ngữ thành *hình bầu dục*. Do phiên âm từ Từ điển thuật ngữ khoa học tiếng Pháp, nên cách đọc và viết trong tài liệu phổ thông tiếng Việt có khác với phiên âm quốc tế (tiếng Anh). Có thể vì lý do không đồng bộ, tài liệu phổ thông tiếng Việt hiện nay ít khi dùng *hình bầu dục* nữa.

#### 1.2. Lược sử ba đường conic

Định nghĩa đầu tiên về mặt cắt của hình nón được tin là do Menaechmus (mất khoảng năm 320 Tr.CN) đưa ra trong nỗ lực giải quyết bài toán *nhân đôi thể tích khối lập phương*. Công trình này đã thất truyền chỉ được nhắc tới trong một số trích dẫn thứ cấp, các đường cong còn chưa được đặt tên và mới đề cập tới trường hợp đặc biệt, góc ở đỉnh của nón bằng $$90^\circ$$. Hình dáng của thiết diện được tạo ra phụ thuộc vào góc giữa mặt phẳng với đường sinh tính về phía đỉnh: góc nhọn sinh ra ellipse, góc vuông sinh ra parabola và góc tù sinh ra (một phần) của hyperbola.

Euclid (mất khoảng năm 300 trước Công nguyên) được cho là đã viết bốn cuốn sách về conic nhưng chúng cũng bị thất lạc.

Archimedes (khoảng 288 – 212 Tr.CN) chắc chắn đã nghiên cứu về conic và đạt được những kết quả sâu sắc như *công thức tính diện tích của hình viên phân parabola*, được trình bày như một phần trong tác phẩm có tầm nhìn và kết quả cách mạng *On Conoids and Spheroids*.

Tiến bộ lớn nhất trong việc nghiên cứu về ba đường conic của người Hy Lạp cổ đại là các kết quả được tập hợp và công bố trong chuyên luận *Conics section* của Apollonius (khoảng 262 – 190 Tr.CN): các đường conic cùng một số tính chất quan trọng của cả 4 loại (vì kể cả đường tròn) đã được định nghĩa một cách đầy đủ, hệ thống như giao tuyến của một mặt phẳng với một mặt nón, trong trường hợp tổng quát của cả nón và phương mặt phẳng. Các tên gọi *ellipse*, *parabola* và *hyperbola* có lẽ được Apollonius đặt ra khi vay mượn từ sách của trường phái Pythagoras về phương pháp ứng dụng diện tích.

Pappus (khoảng 290 – 350) được ghi nhận đã chú giải rõ ràng về định nghĩa ba đường conic thông qua *tiêu điểm* và *đường chuẩn*, bao gồm cả trường hợp đường parabola mà dường như trong công trình của Apollonius đã bị bỏ sót.

Trong thời Trung cổ, thời kỳ toán học bị "chững" ở châu Âu, may mắn thay bản dịch sang tiếng Ả Rập các công trình của Apollonius, Pappus và những nhà kinh điển Hy Lạp khác vẫn được lưu truyền ở thế giới Hồi giáo. Al-Kuhi (khoảng tk. X) đã mô tả các công cụ vẽ conic trên mặt phẳng; Omar Khayam (1048 – 1131), đặc biệt đã ứng dụng các đường conic để tìm nghiệm của phương trình bậc ba.

Quá trình nghiên cứu, phát triển tri thức về Ba đường conic không thực sự liên tục theo thời gian, có lẽ vì người ta *rất khó thấy* được những ứng dụng thực tiễn của chúng, nhất là trong hoàn cảnh các ngành khoa học và công nghệ khác, nhu cầu của nền sản xuất *chưa theo kịp* những trí tưởng tượng của các nhà toán học!

Tận đầu thế kỷ XVII, Johannes Kepler (1571 – 1630, Đức) mới chỉ ra ứng dụng đầu tiên của các đường conic, khi phát hiện về chuyển động của các hành tinh quanh mặt trời. Những vấn đề thiên văn đó đã cho phép tác giả phát triển lý thuyết về hình nón thông qua *nguyên lý liên tục*, có chứa đựng những ý tưởng, mầm mống giống như khái niệm giới hạn trong Giải tích. Chính Kepler là người đầu tiên sử dụng thuật ngữ *focus* để chỉ *tiêu điểm* của các conic (1604) và tìm ra định luật mang tên mình: mọi hành tinh trong hệ mặt trời chuyển động theo các quỹ đạo là các đường ellipse mà (tâm) mặt trời chính là tiêu điểm.

Girard Desargues (1591 – 1661, Pháp) và Blaise Pascal (1623 – 1662, Pháp) khám phá các tính chất tuyệt đẹp của conic, đưa nó thành đối tượng nghiên cứu chính trong lĩnh vực hoàn toàn mới: *hình học xạ ảnh*. *Định lý con bướm* hay *Định lý hình sáu cạnh thần bí* được phát hiện và chứng minh khi cậu bé Blaise mới 17 tuổi. Trường hợp đặc biệt của định lý đối với đường tròn có thể là một bài tập thú vị cho học sinh năng khiếu toán cấp THCS:

**Định lý 1.1 (Định lý con bướm / Pascal).** *Nếu một lục giác nội tiếp một conic thì giao điểm của ba cặp cạnh đối diện thẳng hàng.*

![Hình 3: Định lý Pascal trên đường conic](/public/pi/tap5-so05/figures/fig12-pascal-hexagon.svg)

René Descartes (1596 – 1650, Pháp) và Pierre de Fermat (1607 – 1665) đều áp dụng hình học giải tích vừa được khám phá của mình để nghiên cứu các đường cong cắt từ hình nón, nhưng phải tới John Wallis (1616 – 1703, Anh), các hình nón mới được xem xét như một *mặt bậc hai* trong không gian ba chiều với hệ tọa độ trực chuẩn (chuyên luận *Tractatus de Sectionibus Conicis*, 1655).

Được viết trước đó, nhưng được xuất bản muộn hơn, sách *Elementa Curvarum Linearum* (1659) của Jan de Witt (1625 – 1672, Hà Lan) đã lần đầu tiên xem conic như các *đường bậc hai trong mặt phẳng*, mặc dù mục đích chính của nó là trình bày nghiên cứu của tác giả về việc xây dựng động học của Kepler. Trong sách này, De Witt đã thực sự đưa ra thuật ngữ *đường chuẩn* được sử dụng đến ngày nay.

*Ba đường conic chính là một trong những ví dụ hùng hồn nhất minh chứng cho vai trò dẫn đường của toán học: Một tri thức được ra đời hoàn toàn từ nhu cầu của nội bộ Toán học, hàng ngàn năm sau mới thể hiện rõ giá trị thực tiễn của nó!*

### 2. Ba đường conic trong Toán phổ thông

Việc định nghĩa conic trong chương trình THPT hiện hành, mặc dù tương đối phù hợp với tiến trình hình thành và phát triển của tri thức, nhưng vẫn có những điểm đứt gãy không tránh khỏi. Ta hãy quan sát Sách giáo khoa Hình học 10 ban Cơ bản (Hình 3.18a, tr. 84): vệt nước trên thành chiếc cốc nghiêng và bóng của một biển báo giao thông hình tròn in trên mặt đường được dùng để mở đầu cho bài ellipse. Ngay sau đó (tr. 85) nêu ra định nghĩa phẳng: ellipse là tập hợp các điểm có tổng khoảng cách tới hai điểm cho trước bằng một hằng số! Ở đây, vấn đề toán học được ẩn chứa trong cả hai hình vẽ đều rất sâu sắc:

*(i)* Các hình minh họa trang 84 vừa mô tả, có thật sự là ellipse, theo định nghĩa nguyên thủy của conic hay không?

*(ii)* Tại sao nguyên thủy định nghĩa trong không gian trên mặt nón, "đùng một cái" sách giáo khoa lại đưa ra một định nghĩa phẳng hoàn toàn, không hề có nửa chữ "nón tròn xoay"?

Để thực hiện việc đưa conic từ không gian về mặt phẳng, người ta lần lượt thực hiện:
- **Bước 1.** Đưa conic về trong mặt phẳng (mặt phẳng sinh ra giao tuyến);
- **Bước 2.** Trang bị một hệ trục tọa độ thích hợp để có các *phương trình conic dạng chính tắc*;
- **Bước 3.** Tìm dạng chung, không nhất thiết chính tắc, của phương trình các đường conic trong những hệ trục tọa độ bất kỳ.

#### 2.1. Từ giao tuyến mặt nón tới định nghĩa phẳng

Để thực hiện Bước 1, ta cần các *mặt cầu Dandelin* (Hình 4).

![Hình 4: Các mặt cầu Dandelin](/public/pi/tap5-so05/figures/fig12-dandelin.svg)

Mặt cầu tiếp xúc đồng thời với mặt nón tròn xoay $$\mathcal{N}$$ và mặt phẳng $$(P)$$ được gọi là *mặt cầu Dandelin*. Điểm tiếp xúc của (các) mặt cầu Dandelin với $$(P)$$ được gọi là *tiêu điểm* của $$\mathcal{C}$$. Giao tuyến của mặt phẳng $$(P)$$ với mặt phẳng chứa đường tròn tiếp xúc của (các) mặt cầu Dandelin với $$\mathcal{N}$$ là *(các) đường chuẩn*.

Kí hiệu (các) đường chuẩn là $$\Delta$$ (và $$\Delta'$$ nếu có) và (các) tiêu điểm là $$F$$ (và $$F'$$ nếu có). Conic sẽ được gọi tên chung là $$\mathcal{C}$$, ellipse là $$\mathcal{E}$$, hyperbola là $$\mathcal{H}$$ và parabola là $$\mathcal{P}$$.

**Định lý 2.1 (Bài toán Dandelin).**
1. *Với mọi điểm $$M$$ trên $$\mathcal{C}$$, tỷ số $$\frac{MF}{d(M, \Delta)}$$ bằng một hằng số không thay đổi gọi là **tâm sai** của conic, ký hiệu là $$e$$.*
   - *(a) Ở Hình 4-(3), $$e < 1$$, $$\mathcal{C}$$ là ellipse;*
   - *(b) Ở Hình 4-(1), $$e = 1$$, $$\mathcal{C}$$ là parabola;*
   - *(c) Ở Hình 4-(2), $$e > 1$$, $$\mathcal{C}$$ là hyperbola.*
2. *Ngoài ra:*
   - *(a) Với mọi $$M$$ nằm trên $$\mathcal{E}$$, tổng $$MF + MF'$$ không đổi, bằng khoảng cách giữa hai vành tròn tiếp xúc của hai mặt cầu Dandelin với mặt nón;*
   - *(b) Với mọi $$M$$ nằm trên $$\mathcal{H}$$, hiệu $$\lvert MF - MF' \rvert$$ không đổi, bằng khoảng cách giữa hai vành tròn tiếp xúc của hai mặt cầu Dandelin với mặt nón;*
   - *(c) Mọi điểm $$M$$ nằm trên $$\mathcal{P}$$ cách đều $$F$$ và $$\Delta$$.*

*Nhận xét.* Ngoài ra, ellipse còn có thể được sinh ra từ một *mặt trụ tròn xoay*, cũng nhờ hai mặt cầu Dandelin, cho phép ta giải thích tại sao vệt nước trên thành chiếc cốc nghiêng có một *hình ellipse*. Tuy nhiên trường hợp cái bóng của biển báo giao thông hình tròn lại khác hẳn, không thể dùng mặt cầu Dandelin được mà cần đến kiến thức ngoài chương trình phổ thông về *phép chiếu*.

#### 2.2. Phương trình chính tắc

Để thực hiện Bước 2, người ta chọn hệ trục tọa độ vuông góc thích hợp để có các *phương trình chính tắc*:

$$\mathcal{E}: \frac{x^2}{a^2} + \frac{y^2}{b^2} = 1; \tag{1e}$$

$$\mathcal{H}: \frac{x^2}{a^2} - \frac{y^2}{b^2} = 1; \tag{1h}$$

$$\mathcal{P}: y^2 = 2px. \tag{1p}$$

#### 2.3. Phương trình tổng quát

Để thực hiện Bước 3, ta cần tới các dạng toàn phương:

**Định lý 2.2.** *Mọi đường cong có phương trình tổng quát dạng*

$$Ax^2 + 2Bxy + Cy^2 + 2Dx + 2Ey + F = 0 \tag{2}$$

*đều là đường conic (bao gồm cả các trường hợp suy biến).*

### 3. Tạm kết

Một số tính chất và ứng dụng thú vị của ba đường conic:
- **Ứng dụng 1.** Những đồ thị hàm số quen biết trong chương trình phổ thông đều là conic: hàm bậc nhất, hàm bậc hai, hàm căn thức $$y = mx + n + k\sqrt{px^2 + qx + r}$$, hàm tỷ lệ nghịch, hàm phân thức "bậc nhất/bậc nhất", hàm phân thức "bậc hai/bậc nhất".
- **Ứng dụng 2 (Nén đường tròn).** Nếu nén chiều cao mỗi điểm trên đường tròn theo cùng tỷ lệ, thì nó trở thành một ellipse.
- **Ứng dụng 3 (Gương ellipse, phòng bầu dục).** Mọi chùm phân kỳ tới mặt gương ellipse mà xuất phát từ tiêu điểm $$F$$ đều hội tụ về tiêu điểm $$F'$$ (nhờ đó có thể chế tạo bàn Billiard hình ellipse với lỗ duy nhất ở một tiêu điểm).
- **Ứng dụng 4 (Ăng-ten "chảo").** Một chùm tín hiệu song song, hứng bởi mặt ăng-ten có dạng mặt paraboloid tròn xoay sinh bởi parabola $$\mathcal{P}$$ đều hội tụ về tiêu điểm $$F$$ của nó, là nơi đặt bộ thu sóng.
- **Ứng dụng 5 (Đèn "pha").** Một chùm sáng phân kỳ xuất phát từ bóng đèn đặt ở tiêu điểm của gương parabola, chiếu tới mặt gương sẽ bị phản xạ thành một chùm song song chiếu ra xa phía ngoài gương.
- **Ứng dụng 6 (Hình viên phân kỳ lạ).** Để tính diện tích hình viên phân parabola, Archimedes chỉ đơn giản lấy $$\frac{4}{3}$$ diện tích một tam giác đặc biệt nội tiếp parabola.
- **Ứng dụng 7 (Đan giỏ hoa).** Chỉ bằng các nan hoàn toàn thẳng, có thể đan được một chiếc lẵng chứa hoa rất đẹp hình hyperboloid tròn xoay.

### Tài liệu tham khảo

1. Bộ Giáo dục và Đào tạo. *Chương trình giáo dục phổ thông môn Toán*, 2018.
2. Hoàng Xuân Hãn. *Danh từ khoa học*, Trường Thi xuất bản, 1942.
3. Phan Huy Khải và Nguyễn Đạo Phương. *Tuyển chọn các bài toán về ba đường conic*, NXB Giáo dục Việt Nam, 2001.
4. W. M. Baker. *Algebraic Geometry: A new treatise on analytical conic sections*, London: George Bell and Sons, 1906.
5. W. H. Besant. *Conic sections treated geometrically*, London: George Bell and Sons.
6. J. L. Coolidge. *A History of the Conic Sections and Quadric Surfaces*, Dover Publications, 1968.
7. Georg Glaeser, Hellmuth Stachel, Boris Odehnal. *The Universe of Conics: From the ancient Greeks to 21st century developments*, Springer Spektrum, 2016.
8. A. K. Sharma. *Textbook of Conic Sections*, Discovery Publishing House, 2005.
