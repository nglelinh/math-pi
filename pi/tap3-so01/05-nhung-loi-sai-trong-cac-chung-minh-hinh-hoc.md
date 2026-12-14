---
layout: pi_article
issue_slug: "tap3-so01"
volume: 3
issue: 1
year: 2019
slug: "nhung-loi-sai-trong-cac-chung-minh-hinh-hoc"
section: "Giải toán cùng bạn"
title: "Những lỗi sai trong các chứng minh hình học"
author: "S. L. Tabachnikov"
pages: "22–27"
lang: vi
permalink: /pi/tap3-so01/nhung-loi-sai-trong-cac-chung-minh-hinh-hoc/
---

*(Bài đăng trên Tạp chí Kvant. Hà Minh Thơ dịch từ nguyên bản tiếng Nga.)*

Chắc hẳn tất cả các bạn đều đã từng gặp các "chứng minh" kiểu $$1 = -1$$. Chẳng hạn chứng minh sau:

Giả sử $$a + b = c$$ và $$a = b = 1$$.

Nhân cả hai vế của đẳng thức $$a + b = c$$ với $$a + b$$, ta được:

$$a^2 + 2ab + b^2 = c(a + b).$$

Suy ra

$$a^2 + ab - ac = -b^2 - ab + bc,$$

hay

$$a(a + b - c) = -b(a + b - c).$$

Chia cả hai vế của đẳng thức trên cho $$a + b - c$$, ta thu được một đẳng thức "xàm" $$a = -b$$, hay $$1 = -1$$.

Sau một thoáng để ý, chúng ta sẽ tìm ra ngay chỗ sai trong lập luận trên: không thể chia cho $$a + b - c$$, vì biểu thức đó bằng $$0$$. Rất nhiều những chứng minh tương tự khác cũng sử dụng chính ý tưởng thực hiện phép chia cho $$0$$ "được ngụy trang", và vì thế, chẳng mấy khó khăn để tìm ra chỗ sai trong những chứng minh ấy.

Những chứng minh mắc lỗi của các khẳng định sai quá rõ trong hình học được biết đến ít hơn. Việc tìm ra những chỗ sai trong các chứng minh hình học như thế thường là những bài toán không đơn giản, giúp ta học hỏi được nhiều điều. Đã có hẳn một cuốn sách tuyệt vời đề cập những bài toán như vậy, của Ia. S. Dubnov, *"Những lỗi sai trong các chứng minh hình học"* (M.: NXB Khoa học, 1969). Cuốn sách chứa trong nó 15 "chứng minh" hình học, cùng những phân tích toàn diện, đầy đủ các "chứng minh" đó; rất tiếc rằng, đã rất lâu rồi, cuốn sách này không được tái bản. Chúng tôi sẽ dẫn ra đây một trong các "chứng minh" đó.

Bạn hãy chú ý theo dõi từng bước lập luận và cố gắng tìm ra chỗ sai.

**"Định lý".** *Tất cả các tam giác cùng là tam giác cân.*

*Chứng minh.* Xét tam giác $$ABC$$ (xem Hình 1). Kẻ phân giác trong của góc $$B$$, và đường trung trực của cạnh $$AC$$. (Dưới đây, ta sẽ gọi tắt là "phân giác" và "đường trung trực".) Gọi $$N$$ là giao điểm của chúng. Hạ các đường vuông góc $$NP$$ và $$NQ$$ tới các đường thẳng $$AB$$ và $$BC$$.

Vì điểm $$N$$ thuộc phân giác nên nó cách đều các đường thẳng $$AB$$ và $$BC$$. Suy ra

$$PN = QN.$$

Vì điểm $$N$$ thuộc đường trung trực nên nó cách đều các điểm $$A$$ và $$C$$. Suy ra

$$AN = CN.$$

![Hình 1](/public/pi/tap3-so01/figures/tabachnikov-hinh1.svg)

Do đó, các tam giác vuông $$ANP$$ và $$CNQ$$ bằng nhau, theo trường hợp cạnh huyền – cạnh góc vuông; suy ra

$$\angle NAP = \angle NCQ.$$

Hơn nữa, vì tam giác $$ANC$$ là tam giác cân nên suy ra

$$\angle NAM = \angle NCM.$$

Cộng các cặp góc bằng nhau trên đây, ta được

$$\angle PAM = \angle QCM.$$

Nghĩa là, ta có

$$\angle BAM = \angle BCM,$$

và vì thế, tam giác $$ABC$$ là một tam giác cân.

Chứng minh kết thúc. Và có lẽ, bạn đã có một số điều muốn phản bác. Tôi sẽ thử cố đoán một số điều trong những điều đó và trả lời bạn.

*Phản bác 1.* Vì sao chúng ta cho rằng phân giác và đường trung trực cắt nhau? Chúng có thể song song chứ.

*Trả lời.* Nếu phân giác song song với đường trung trực thì nó sẽ vuông góc với cạnh $$AC$$. Do đó, nó cũng đồng thời là đường cao của tam giác $$ABC$$. Vì thế, tam giác đó là một tam giác cân. Bạn thấy đấy, trong trường hợp này, kết luận $$ABC$$ là tam giác cân vẫn giữ nguyên giá trị!

*Phản bác 2.* Nhưng phân giác có thể trùng với đường trung trực.

*Trả lời.* Tôi có ngay hai câu trả lời cho phản bác của bạn. Thứ nhất, trong trường hợp này, phân giác cũng sẽ trùng với đường cao, và tam giác, vì thế, vẫn là tam giác cân. Thứ hai, nếu phân giác trùng với đường trung trực thì điểm $$N$$ có thể lấy tùy ý trên phân giác và thực hiện lại tất cả các lập luận của chứng minh trên.

*Phản bác 3.* Nhưng nếu phân giác cắt đường trung trực tại một điểm nằm trên cạnh $$AC$$, nghĩa là $$M \equiv N$$, thì sao?

*Trả lời.* Trong trường hợp này, phân giác trùng với đường trung tuyến $$BM$$. Từ đây, dễ dàng suy ra tam giác $$ABC$$ vẫn là tam giác cân.

*Phản bác 4.* Các ông chưa xét trường hợp phân giác cắt đường trung trực tại một điểm nằm trong tam giác $$ABC$$.

*Trả lời.* Trường hợp này được mô tả ở Hình 2 dưới đây.

![Hình 2](/public/pi/tap3-so01/figures/tabachnikov-hinh2.svg)

Bằng các lập luận tương tự như đã thực hiện khi xét Hình 1, ta sẽ đi đến các kết luận rằng

$$AN = NC, \quad NP = NQ,$$

và do đó

$$\triangle APN = \triangle CQN.$$

Vì thế

$$\angle NAP = \angle NCQ.$$

Hơn nữa, tam giác $$ANC$$ là tam giác cân nên

$$\angle NAM = \angle NCM.$$

Cộng các cặp góc bằng nhau trên đây, ta được

$$\angle BAC = \angle BCA.$$

Suy ra, $$ABC$$ là một tam giác cân.

Hơn thế, người ta còn có thể dẫn ra một "đòn phản công" khác cho phản bác nêu trên: trường hợp được mô tả ở Hình 2 là không thể, vì phân giác trong của một tam giác luôn nằm giữa trung tuyến và đường cao cùng xuất phát từ một đỉnh.

*Phản bác 5.* Phân giác cắt đường trung trực tại một điểm nằm ngoài tam giác $$ABC$$, nhưng các điểm $$P, Q$$ có thể nằm trong các cạnh của nó chứ!

*Trả lời.* Trường hợp các điểm $$P, Q$$ nằm trong các cạnh của tam giác $$ABC$$ được thể hiện ở Hình 3.

Trong trường hợp này, ta vẫn có $$AN = NC$$ và $$NP = NQ$$. Vì thế, các tam giác vuông $$ANP, CNQ$$ bằng nhau, và $$\angle NAP = \angle NCQ$$.

![Hình 3](/public/pi/tap3-so01/figures/tabachnikov-hinh3.svg)

Hơn nữa, $$\triangle ANC$$ là tam giác cân; do đó

$$\angle NAM = \angle NCM.$$

Lấy đẳng thức góc thứ nhất trừ cho đẳng thức góc thứ hai, ta được

$$\angle BAC = \angle BCA,$$

tức, $$\triangle ABC$$ là tam giác cân.

Như thế, tôi đã thành công trong việc hóa giải năm phản bác của bạn. Tôi đề nghị bạn, độc giả thân mến, dừng lại tại đây và cố tìm ra một phản bác mang tính quyết định, chống lại "chứng minh" đã dẫn trên đây. Nếu không nghĩ ra, bạn có thể đọc nó ở cuối bài viết này.

---

À ha, bây giờ các bạn sẽ nhìn nhận các hình vẽ với một sự ngờ vực lớn hơn trước. Rất có thể, một số bạn đọc, thậm chí, còn muốn đi xa hơn nữa: thực hiện tất cả các chứng minh toán học bằng các lập luận logic hình thức tuyệt đối, không quan tâm đến các biểu diễn trực quan, và bằng cách này, loại trừ khả năng mắc sai lầm. Các nhà toán học chuyên nghiệp thường thỏa mãn với việc các chứng minh của họ được trình bày một cách hình thức. Tuy nhiên, theo lẽ thường, họ lại sử dụng rộng rãi mọi biểu diễn trực quan có thể, trong số đó có các hình vẽ. Điều này được giải thích bằng việc các kết luận hình thức dài hơn đáng kể các chứng minh thông thường, tiếp nhận và nghĩ ra chúng khó khăn hơn rất nhiều (so với việc tiếp nhận và nghĩ ra các chứng minh thông thường – HMT). Vì thế, chẳng đáng để chúng ta chối bỏ các hình vẽ, các biểu diễn trực quan trong chứng minh các định lý hình học; điều cần làm là học cách sử dụng chúng cho đúng. Việc giải các bài toán dưới đây sẽ giúp các bạn làm điều đó; các bài toán này cũng được trích ra từ cuốn sách đã được nhắc đến của Ia. S. Dubnov.

**Các bài toán.** *Hãy tìm những lỗi sai trong các chứng minh dưới đây.*

**1.** Ta biết rằng, *tổng các góc trong của một tam giác bằng $$180^\circ$$*. Chứng minh của khẳng định này dựa trên tiên đề song song. Bây giờ, chúng tôi sẽ đưa ra một *chứng minh* không sử dụng tiên đề song song. Phân chia tam giác $$ABC$$ tùy ý thành hai tam giác (xem Hình 4).

![Hình 4](/public/pi/tap3-so01/figures/tabachnikov-hinh4.svg)

Ký hiệu $$x$$ là tổng các góc trong của một tam giác, mà hiện ta chưa biết bằng bao nhiêu. Khi đó

$$\angle 1 + \angle 2 + \angle 6 = x \quad \text{và} \quad \angle 3 + \angle 4 + \angle 5 = x.$$

Cộng hai đẳng thức trên, ta được:

$$\angle 1 + \angle 2 + \angle 3 + \angle 4 + \angle 5 + \angle 6 = 2x.$$

Mà $$\angle 5 + \angle 6 = 180^\circ$$, còn $$\angle 1 + \angle 2 + \angle 3 + \angle 4$$ là tổng các góc trong của tam giác $$ABC$$, nghĩa là bằng $$x$$, nên ta có:

$$x + 180^\circ = 2x;$$

từ đó, $$x = 180^\circ$$.

**2.** Chứng minh "định lý": *Hình chữ nhật, nội tiếp một hình vuông, cũng là một hình vuông.*

(Hình chữ nhật có bốn đỉnh nằm trên bốn cạnh của một hình vuông được gọi là *hình chữ nhật nội tiếp hình vuông đó* – HMT.)

Xét hình vuông $$ABCD$$; giả sử $$KLMN$$ là một hình chữ nhật, nội tiếp hình vuông đó (xem Hình 5).

![Hình 5](/public/pi/tap3-so01/figures/tabachnikov-hinh5.svg)

Gọi $$O$$ là tâm của hình vuông $$ABCD$$ (tức là giao điểm của hai đường chéo).

Hạ các đoạn vuông góc $$KP \perp AD$$ và $$NQ \perp CD$$. Các đoạn vuông góc đó có độ dài bằng độ dài cạnh của hình vuông, và vì thế, chúng có độ dài bằng nhau. Các đoạn thẳng $$KM$$ và $$LN$$ cũng có độ dài bằng nhau, vì chúng là các đường chéo của hình chữ nhật $$KLMN$$. Suy ra, các tam giác vuông $$KPM$$ và $$NQL$$ bằng nhau, theo trường hợp cạnh huyền – cạnh góc vuông. Do đó, $$\angle KMP = \angle NLQ$$.

Xét tứ giác $$OLDM$$. Vì $$\angle OMP = \angle OLQ$$ nên tổng các góc $$OLD$$ và $$OMD$$ bằng $$180^\circ$$. Suy ra, tổng hai góc đối diện khác của tứ giác $$OLDM$$ cũng bằng $$180^\circ$$, nghĩa là

$$\angle MOL + \angle MDL = 180^\circ.$$

Nhưng $$\angle MDL = 90^\circ$$, nên $$\angle MOL$$ cũng là một góc vuông. Suy ra, $$KLMN$$ là một hình chữ nhật có hai đường chéo vuông góc với nhau, tức là một hình vuông.

**3.** Chứng minh "định lý": *Đường vuông góc và đường xiên đối với cùng một đường thẳng không cắt nhau.*

Xét đường xiên $$AP$$ và đường vuông góc $$BQ$$ đối với đoạn thẳng $$AB$$ (Hình 6).

![Hình 6](/public/pi/tap3-so01/figures/tabachnikov-hinh6.svg)

Gọi $$C$$ là trung điểm đoạn thẳng $$AB$$. Trên các tia $$AP$$ và $$BQ$$, tương ứng lấy các điểm $$A_1$$ và $$B_1$$ sao cho các đoạn thẳng $$AA_1$$ và $$BB_1$$ có độ dài bằng độ dài đoạn $$AC = BC$$. Ta sẽ chứng minh rằng, các tia $$AP$$ và $$BQ$$ không cắt nhau tại điểm nằm trên các đoạn thẳng $$AA_1$$ và $$BB_1$$.

Thật vậy, nếu như tồn tại giao điểm $$K$$ thì sẽ có tam giác $$AKB$$, với

$$AK \le AA_1 \quad \text{và} \quad BK \le BB_1;$$

suy ra

$$AK + KB \le AA_1 + BB_1 = AB.$$

Bất đẳng thức vừa nhận được mâu thuẫn với định lý "Trong một tam giác, tổng độ dài của hai cạnh bất kỳ lớn hơn độ dài cạnh còn lại".

Nối hai điểm $$A_1, B_1$$ với nhau, và lặp lại việc dựng điểm nêu trên. Ta sẽ thu được các điểm $$A_2$$ và $$B_2$$, với $$A_1A_2 = A_1C_1 = C_1B_1 = B_1B_2$$. Giống như trên, ta chứng minh được các tia $$AP$$ và $$BQ$$ không cắt nhau tại điểm nằm trên các đoạn thẳng $$A_1A_2$$ và $$B_1B_2$$. Từ đó, $$A_2$$ và $$B_2$$ là các điểm phân biệt, và quá trình dựng điểm có thể tiếp tục mãi mãi. Suy ra, các tia $$AP$$ và $$BQ$$ không cắt nhau.

**4.** Chứng minh *tất cả các đường tròn đều có cùng chu vi*.

![Hình 7](/public/pi/tap3-so01/figures/tabachnikov-hinh7.svg)

Đường tròn lớn ở Hình 7 thực hiện đúng một vòng quay, khi lăn từ điểm $$A$$ đến điểm $$B$$. Suy ra, khoảng cách $$AB$$ bằng chu vi đường tròn lớn. Đường tròn nhỏ nằm trong đường tròn lớn cũng thực hiện đúng một vòng quay, khi lăn từ điểm $$C$$ đến điểm $$D$$. Suy ra, $$CD$$ bằng chu vi đường tròn nhỏ. Vì các đoạn thẳng $$AB$$ và $$CD$$, hiển nhiên, có độ dài bằng nhau, nên cả hai đường tròn có cùng chu vi.

**5.** Ai cũng biết, chu vi đường tròn bán kính $$R$$ bằng $$2\pi R$$. Tuy nhiên, chúng tôi sẽ "chứng minh" *chu vi đường tròn bằng hai lần đường kính của nó*.

Dựng nửa đường tròn đường kính $$AB$$ (Hình 8).

![Hình 8](/public/pi/tap3-so01/figures/tabachnikov-hinh8.svg)

Chia đoạn thẳng $$AB$$ thành hai phần bằng nhau bởi điểm $$C$$, rồi dựng trên các đoạn thẳng $$AC$$ và $$CB$$ hai nửa đường tròn, nằm ở hai nửa mặt phẳng đối nhau, bờ $$AB$$. Mỗi nửa đường tròn dựng được có đường kính bằng một nửa đường kính của nửa đường tròn ban đầu. Vì thế, chu vi của chúng bằng một nửa chu vi của nửa đường tròn ban đầu. Suy ra, độ dài của đường lượn sóng, được đánh dấu bởi $$1$$ trong Hình 8, bằng chu vi của nửa đường tròn ban đầu.

Bây giờ, chia mỗi đoạn thẳng $$AC$$ và $$CB$$ thành hai phần bằng nhau, rồi dựng đường lượn sóng $$2$$. Độ dài của đường lượn sóng này cũng bằng chu vi của nửa đường tròn ban đầu.

Tiếp tục quá trình trên, ta sẽ nhận được ở mỗi bước một đường lượn sóng, có độ dài bằng độ dài đường lượn sóng dựng được ở bước ngay trước. Khoảng cách từ các điểm nằm trên mỗi đường lượn sóng đến đường thẳng $$AB$$ không vượt quá bán kính của các nửa đường tròn tạo nên đường lượn sóng ấy, nghĩa là, tiến đến $$0$$. Suy ra, dãy các đường lượn sóng tiến đến đoạn thẳng $$AB$$. Vì độ dài của mỗi đường lượn sóng thuộc dãy đều bằng chu vi của nửa đường tròn ban đầu, nên độ dài của đoạn thẳng $$AB$$ cũng phải bằng như thế. Do đó, chu vi của đường tròn bằng hai lần đường kính của nó.

**6.** Chứng minh *diện tích của mặt cầu bán kính $$R$$ bằng $$\pi^2 R^2$$*.

Xét nửa mặt cầu với cực $$O$$ và chia đường xích đạo của nó thành $$n$$ phần bằng nhau (Hình 9).

![Hình 9](/public/pi/tap3-so01/figures/tabachnikov-hinh9.svg)

Diện tích của nửa mặt cầu gấp $$n$$ lần diện tích của mỗi tam giác cầu nhỏ, được biểu thị ở Hình 9.

Xét một tam giác cầu nhỏ. Cạnh đáy của nó bằng $$2\pi R/n$$, và độ dài đường cao tiến đến $$\pi R/2$$, khi $$n \to +\infty$$. Suy ra, diện tích của nó tiến đến $$\pi^2 R^2 / 2n$$. Vì thế, diện tích của nửa mặt cầu bằng

$$n \cdot \frac{\pi^2 R^2}{2n} = \frac{\pi^2 R^2}{2},$$

và do đó, diện tích của mặt cầu bằng $$\pi^2 R^2$$.

---

Bạn hãy suy nghĩ, tìm lời giải cho các bài toán nêu trên. (Bạn sẽ có cơ hội so sánh lời giải của mình với lời giải đúng của các bài toán đó, sẽ được đăng tải trên Tạp chí Pi tập 3, số tháng 4.2019 – BBT Tạp chí Pi.)

Còn bây giờ, đã tới thời điểm chúng tôi thực hiện lời hứa của mình – "bật mí" phản bác quyết định, chống lại "chứng minh" đã được trình bày ở phần đầu bài viết này.

**Phản bác quyết định.** *Ngoại trừ trường hợp đặc biệt $$\triangle ABC$$ là tam giác cân, đường trung trực và phân giác sẽ cắt nhau tại điểm $$N$$ nằm ngoài tam giác, còn các chân đường vuông góc hạ từ điểm $$N$$ xuống các cạnh $$AB$$ và $$BC$$ bắt buộc phải phân bố như sau: một chân nằm trong cạnh, và chân kia nằm ở phần kéo dài của cạnh còn lại (Hình 10).*

![Hình 10](/public/pi/tap3-so01/figures/tabachnikov-hinh10.svg)

Khi đó, $$\triangle APN$$ vẫn bằng $$\triangle CQN$$, và

$$\angle NAP = \angle NCQ.$$

Ngoài ra, ta vẫn có

$$\angle NAM = \angle NCM.$$

Tuy nhiên, lúc này

$$\angle BAC = \angle NAP - \angle NAM,$$

còn

$$\angle BCA = 180^\circ - (\angle NCQ + \angle NCM).$$

Từ hai đẳng thức vừa nêu trên, tất nhiên, không thể suy ra sự bằng nhau của các góc $$BAC$$ và $$BCA$$.

Thật vui, nếu phản bác nêu trên chưa làm bạn cảm thấy thỏa mãn. Bởi lẽ, chúng ta *cần phải chứng minh* các đường, các điểm phân bố đúng như ở Hình 10 (hoặc "ngược lại": $$Q \in [BC]$$, $$P \notin [AB]$$). ($$[XY]$$ ký hiệu đoạn thẳng $$XY$$ – HMT.) Dưới đây, chúng tôi trình bày chứng minh đó.

Vẽ đường tròn ngoại tiếp tam giác $$ABC$$, và giả sử $$AB > BC$$. Theo tính chất của góc nội tiếp, phân giác trong của $$\angle B$$ cắt $$\widehat{AC}$$ không chứa $$B$$ tại điểm chính giữa của cung ấy. Đường trung trực của cạnh $$AC$$ cũng đi qua điểm chính giữa đó. Vì thế, $$N$$ nằm ngoài tam giác $$ABC$$, và là điểm chính giữa của $$\widehat{AC}$$ không chứa $$B$$.

Vì $$AB > BC$$ nên số đo của $$\widehat{AB}$$ không chứa $$C$$ lớn hơn số đo của $$\widehat{BC}$$ không chứa $$A$$. Suy ra

$$\widehat{BAN} = \widehat{BA} + \widehat{AN} > \widehat{BC} + \widehat{CN} = \widehat{BCN}.$$

Do đó, $$\widehat{BAN}$$ lớn hơn nửa đường tròn, còn $$\widehat{BCN}$$ nhỏ hơn nửa đường tròn. Suy ra, $$\angle NCB$$ là góc tù, còn $$\angle NAB$$ là góc nhọn. Vì thế, điểm $$Q$$ nằm ở phần kéo dài của cạnh $$BC$$, còn điểm $$P$$ nằm trong cạnh $$AB$$.

*(Nhóm GTCB hy vọng rằng, bài viết nhỏ trên đây đã giúp bạn có những phút thư giãn bổ ích và lý thú, trong tiết trời ấm áp, lãng mạn của một Mùa Xuân mới – Xuân Kỷ Hợi.)*
