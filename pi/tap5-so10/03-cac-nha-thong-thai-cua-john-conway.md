---
layout: pi_article
issue_slug: "tap5-so10"
volume: 5
issue: "10"
year: 2021
slug: "cac-nha-thong-thai-cua-john-conway"
section: "Quán Toán"
title: "Các nhà thông thái của John Conway"
author: "K. Knop (Quỳnh Lam dịch)"
pages: "16–20"
lang: vi
permalink: /pi/tap5-so10/cac-nha-thong-thai-cua-john-conway/
---

*(Kvant, số 8/2020)*

Nhà toán học nổi tiếng John Horton Conway nổi tiếng không chỉ với lý thuyết trò chơi tổ hợp mà còn vì những đóng góp to lớn của ông trong đố vui toán học. Lần đầu tiên tôi nghe thấy một trong những vấn đề hấp dẫn nhất của Conway trong lời kể lại của T. Khovanova [1], và chính câu chuyện đó là cơ sở cho bài viết này. Bài toán như sau:

> Đêm qua, tôi đi cùng chuyến xe buýt với hai nhà thông thái và tình cờ nghe được cuộc trò chuyện của họ:
>
> **A:** Tôi có mấy đứa con, tuổi của mỗi đứa là một số nguyên dương, và tổng của chúng bằng số của tuyến xe buýt này và tích là tuổi của chính tôi.
>
> **B:** Thật thú vị! Có lẽ nếu bạn cho tôi biết tuổi của bạn và số con của bạn, tôi có thể tính được tuổi của chúng?
>
> **A:** Không, bạn không thể.
>
> **B:** Aha! Thế thì, tôi đã tìm ra tuổi của bạn.
>
> *Hỏi số của tuyến xe buýt chúng tôi đã đi?*

Tôi sẽ bắt đầu với các bình luận. Tác giả của câu đố – John Conway – đã cẩn thận suy nghĩ về toàn bộ câu chuyện của mình. Đặc biệt, một chiếc xe buýt (*bus*) đã được chọn làm bối cảnh hành động, bởi vì, cùng với tuổi của nhà thông thái đầu tiên (*age*) và số con của ông ta (*children*), Conway có được các ký hiệu thuận tiện cho ba giá trị số – $$a$$, $$b$$, $$c$$. Có lẽ tôi cũng sẽ giữ những ký hiệu này. Vì vậy, hãy đặt $$a$$ là tuổi của nhà thông thái đầu tiên, $$b$$ – số của tuyến xe buýt (chúng ta chưa biết, nhưng nhà thông thái thứ hai biết) và $$c$$ – số con của nhà thông thái thứ nhất.

Nhận xét thứ hai liên quan đến cụm từ nhà thông thái A “Không, bạn không thể”. Trong câu nói này, nhà thông thái không nghi ngờ gì về khả năng trí tuệ của bạn mình. Có nghĩa là ngay cả đối với một bộ ba số $$a, b, c$$ đã biết hoàn toàn thì cũng không thể xác định rõ ràng tuổi của trẻ em. Nói cách khác, có một số nhóm tuổi khác nhau của trẻ em có cùng giá trị $$a, b, c$$. Hãy gọi những tập hợp tuổi như vậy là *tập Conway*, hoặc *$$C$$–bộ*.

Điều làm cho câu đố này trở nên thu hút là để giải nó không hề dễ. Nếu chúng ta biết tuổi của nhà thông thái (số $$a$$), thì chúng ta có thể liệt kê các ước số của $$a$$ và tìm tất cả các biến thể của tổng của chúng. Nếu số của xe buýt ($$b$$) được biết, có thể phân tích nó theo nhiều cách khác nhau thành tổng các số hạng và có được các lựa chọn cho tích của chúng. Và ngay cả khi chúng ta chỉ biết số trẻ em ($$c$$), nói chung số trường hợp phải kiểm tra không lớn lắm. Một số người quen của tôi đã dành vài giờ để lập trình danh sách các lựa chọn, và chỉ sau đó họ mới tìm ra cách tiếp cận giải pháp chính xác.

Có đúng là vấn đề dường như chưa được xác định hoàn toàn, tức là có các lời giải khác nhau?

Chẳng hạn, đây là một trong những lý luận điển hình. Giả sử họ đang ở trên xe buýt tuyến số $$21$$ ($$b = 21$$), nhà thông thái $$96$$ tuổi ($$a = 96$$) và anh ta có ba người con ($$c = 3$$). Điều này có nghĩa là tuổi của chúng là ba số tự nhiên có tổng là $$21$$ và tích là $$96$$. Có hai bộ ba số như vậy:

$$(1, 8, 12) \quad \text{và} \quad (2, 3, 16),$$

tức là thực sự nếu ngay cả nhà thông thái thứ hai phát hiện ra tất cả những điều này, anh ta sẽ không thể xác định tuổi của những đứa trẻ. Câu trả lời này không đủ tốt sao? Tại sao không? Phải chăng chúng ta vẫn chưa tìm thấy những con số thỏa mãn tất cả các điều kiện từ cuộc đối thoại của các nhà thông thái?

Không, chúng ta chưa tìm thấy. Câu trả lời “$$96$$ tuổi, xe buýt số $$21$$, $$3$$ người con” chưa tốt vì nó không tính đến dòng cuối cùng – rằng nhà thông thái B đã có thể tìm ra tuổi của nhà thông thái A. Liệu anh ta có thể làm điều này nếu anh ta biết chỉ số xe buýt? Nói cách khác, tồn tại không một $$C$$–bộ nào khác có cùng $$b$$ nhưng khác $$a$$? Để trả lời câu hỏi này, chúng ta hãy phát biểu nó theo cách khác. Liệu có hay không $$C$$–bộ ba với số $$b$$ nhỏ hơn và với $$a$$ nhận giá trị khác? Nếu có một bộ ba như vậy, thì bạn có thể chỉ cần thêm vào chúng vài đứa trẻ một tuổi để tổng các số (số $$b$$) trong $$C$$–bộ có kết quả bằng $$21$$. Trong trường hợp này, tích (số $$a$$, nghĩa là tuổi của nhà thông thái) sẽ không thay đổi và vẫn khác với tích cũ. Thực tế, các $$C$$–bộ ba như vậy rất dễ tìm thấy: ví dụ, chúng là $$(1, 5, 8)$$ và $$(2, 2, 10)$$. Bằng cách thêm những đứa trẻ một tuổi vào trong một $$C$$–bộ này, bạn có thể nhận được một $$C$$–bộ với $$b \ge 14$$ bất kỳ (và tuổi của nhà thông thái là $$40$$ tuổi). Và từ các $$C$$–bộ $$(1, 6, 6)$$ và $$(2, 2, 9)$$, một phép toán tương tự sẽ cho ra một $$C$$–bộ với $$b \ge 13$$ bất kỳ, khi đó nhà thông thái $$36$$ tuổi. Do đó, số xe buýt không thể nhiều hơn $$13$$ – nếu không, nhà thông thái B sẽ không thể biết được bạn mình $$40$$ hay $$36$$ tuổi (và có lẽ một số lựa chọn khác nữa).

Chúng ta dường như đã tóm được đúng “thóp” câu đố này. Chúng ta cần tìm số xe buýt nhỏ nhất cung cấp hai $$C$$–bộ – và khi đó tất cả các giá trị tiếp theo của các số tuyến xe sẽ không phù hợp.

## Một vài thảo luận ngoại đề

Liệu nhà thông thái A có thể chỉ có một con? Rõ ràng là không: khi đó tuổi của đứa trẻ sẽ trùng với số xe buýt, và với tuổi của A, và đây là trường hợp duy nhất khi $$b = a$$. Vì vậy, sau khi nhận ra (tính toán) $$a$$, nhà thông thái B sẽ xác định ngay số trẻ em (với $$1$$) và tuổi của đứa trẻ này – nhưng chúng ta phải tin A, người khẳng định rằng điều này không thể làm được.

Còn hai đứa trẻ ($$c = 2$$) thì sao? Sau đó, sau khi tính tuổi của $$a$$ và biết số của xe buýt $$b$$, nhà thông thái B sẽ biết tổng và tích của hai số tự nhiên. Liệu anh ta có thể tự tìm ra những con số không? Sự tương tự hình học của bài toán này là: biết chu vi và diện tích hình chữ nhật, tìm độ dài các cạnh (Hình 1).

![Hình chữ nhật kích thước x, y với xy = a và x + y = b](/public/pi/tap5-so10/figures/conway-rectangle.svg)

*Hình 1.*

Trong trường hợp này, bạn có thể tự tìm ra các số (trong phát biểu hình học – các cạnh của hình chữ nhật) cho dù chúng có thể không phải là số nguyên. Nhưng để làm điều này, bạn cần biết cách giải phương trình bậc hai. Trong trường hợp của chúng ta, ta có thể tìm một cách đơn giản: tìm tất cả các cặp số có tổng cho trước, bắt đầu bằng cặp số $$1$$ và $$b - 1$$, sau đó “đưa các số lại gần nhau hơn” – tích của chúng sẽ tăng lên. Cho đến tích bằng $$a$$, ta tìm được lời giải. Vì vậy, ngay cả đối với hai đứa trẻ, A không thể nói “Không”. Do đó, khi suy luận, có thể loại bỏ các khả năng có một hoặc hai con.

Có thể loại bỏ điều khác nữa không? Vâng. Vì chúng ta muốn tìm số của tuyến xe buýt bé nhất có thể, cho phép tồn tại sự không duy nhất trong việc lựa chọn độ tuổi của những đứa trẻ, nên các $$C$$–bộ khác nhau không được cùng có các số giống nhau – bởi vì nếu có, thì chúng có thể bị xóa khỏi mỗi bộ, và số của xe buýt sẽ có thể nhỏ đi. Ví dụ: nếu một trong các tập có một đứa trẻ một tuổi, thì trong các tập còn lại không thể có. Do đó, ở một trong các $$C$$–bộ, tất cả trẻ em đều trên một tuổi.

Hãy tóm tắt các kết quả tạm thời. Bây giờ chúng ta sẽ tìm các phép phân tách của số xe buýt $$b$$ thành tổng của một số số tự nhiên lớn hơn $$1$$. Trong trường hợp này, chúng ta chỉ xem xét các phép phân tách như vậy trong đó số số hạng ít nhất là $$3$$ và bản thân số xe buýt là nhiều nhất $$12$$ (bởi vì đối với $$13$$, chúng ta đã biết cặp $$C$$–bộ bắt buộc, nhưng chúng ta muốn tìm một bộ thậm chí còn nhỏ hơn hoặc đảm bảo rằng nó không tồn tại).

Bắt đầu nhé! Sắp xếp các lựa chọn chắc chắn không phải là công việc dễ chịu nhất, nhưng đôi khi nó là cần thiết để giải quyết thành công các vấn đề trong cuộc sống. Trong các phép thử của chúng tôi, chúng tôi sẽ đánh dấu `>` các dòng mà giá trị của $$a$$ xuất hiện hơn một lần (trong toàn bộ lần thử) và với các giá trị của $$b$$ khác nhau.

Đầu tiên, chúng ta liệt kê các khai triển trong đó mỗi số hạng lớn hơn $$1$$:

- $$b = 6 = 2 + 2 + 2 \quad (a = 8)$$
- $$> b = 7 = 2 + 2 + 3 \quad (a = 12)$$
- $$> b = 8 = 2 + 2 + 2 + 2 \quad (a = 16)$$
- $$> b = 8 = 2 + 2 + 4 \quad (a = 16)$$
- $$> b = 8 = 2 + 3 + 3 \quad (a = 18)$$
- $$> b = 9 = 2 + 2 + 2 + 3 \quad (a = 24)$$
- $$b = 9 = 2 + 2 + 5 \quad (a = 20)$$
- $$> b = 9 = 2 + 3 + 4 \quad (a = 24)$$
- $$b = 9 = 3 + 3 + 3 \quad (a = 27)$$
- $$> b = 10 = 2 + 2 + 2 + 2 + 2 \quad (a = 32)$$
- $$> b = 10 = 2 + 2 + 2 + 4 \quad (a = 32)$$
- $$> b = 10 = 2 + 2 + 3 + 3 \quad (a = 36)$$
- $$> b = 10 = 2 + 2 + 6 \quad (a = 24)$$
- $$> b = 10 = 2 + 3 + 5 \quad (a = 30)$$
- $$> b = 10 = 2 + 4 + 4 \quad (a = 32)$$
- $$> b = 10 = 3 + 3 + 4 \quad (a = 36)$$
- $$> b = 11 = 2 + 2 + 2 + 2 + 3 \quad (a = 48)$$
- $$b = 11 = 2 + 2 + 2 + 5 \quad (a = 40)$$
- $$> b = 11 = 2 + 2 + 3 + 4 \quad (a = 48)$$
- $$> b = 11 = 2 + 3 + 3 + 3 \quad (a = 54)$$
- $$b = 11 = 2 + 2 + 7 \quad (a = 28)$$
- $$> b = 11 = 2 + 3 + 6 \quad (a = 36)$$
- $$b = 11 = 2 + 4 + 5 \quad (a = 40)$$
- $$b = 11 = 3 + 3 + 5 \quad (a = 45)$$
- $$> b = 11 = 3 + 4 + 4 \quad (a = 48)$$
- $$b = 12 = 2 + 2 + 2 + 2 + 2 + 2 \quad (a = 64)$$
- $$b = 12 = 2 + 2 + 2 + 2 + 4 \quad (a = 64)$$
- $$b = 12 = 2 + 2 + 2 + 3 + 3 \quad (a = 72)$$
- $$> b = 12 = 2 + 2 + 2 + 6 \quad (a = 48)$$
- $$b = 12 = 2 + 2 + 3 + 5 \quad (a = 60)$$
- $$b = 12 = 2 + 2 + 4 + 4 \quad (a = 64)$$
- $$b = 12 = 2 + 3 + 3 + 4 \quad (a = 72)$$
- $$b = 12 = 3 + 3 + 3 + 3 \quad (a = 81)$$
- $$> b = 12 = 2 + 2 + 8 \quad (a = 32)$$
- $$b = 12 = 2 + 3 + 7 \quad (a = 42)$$
- $$> b = 12 = 2 + 4 + 6 \quad (a = 48)$$
- $$b = 12 = 2 + 5 + 5 \quad (a = 50)$$
- $$> b = 12 = 3 + 3 + 6 \quad (a = 54)$$
- $$b = 12 = 4 + 4 + 4 \quad (a = 64)$$

Việc liệt kê vẫn chưa kết thúc: còn những $$C$$–bộ có thành phần bằng $$1$$, và có lẽ chúng còn nhiều hơn. Làm thế nào để đối phó với chúng?

Chúng ta sẽ không viết chúng ra từng bộ một, mà xét thêm các bộ gồm một và hai thành phần, rồi so sánh với các bộ ở bảng trên – nhớ lại rằng thêm một hoặc một số số $$1$$:

- (i) không thay đổi tích;
- (ii) tăng số đứa con một cách tương ứng;
- (iii) tăng số $$b$$ lên cùng một lượng như vậy, tức là tổng số tuổi của những đứa con.

Như vậy ta xét các bộ có một hoặc hai thành phần như sau:

- $$b = 2 = 2 \quad (a = 2)$$
- $$b = 3 = 3 \quad (a = 3)$$
- ...
- $$b = 11 = 11 \quad (a = 11)$$
- $$b = 4 = 2 + 2 \quad (a = 4)$$
- $$> b = 5 = 2 + 3 \quad (a = 6)$$
- $$> b = 6 = 3 + 3 \quad (a = 9)$$
- $$> b = 6 = 2 + 4 \quad (a = 8)$$
- $$> b = 7 = 3 + 4 \quad (a = 12)$$
- $$> b = 7 = 2 + 5 \quad (a = 10)$$
- $$> b = 8 = 4 + 4 \quad (a = 16)$$
- $$b = 8 = 3 + 5 \quad (a = 15)$$
- $$> b = 8 = 2 + 6 \quad (a = 12)$$
- $$b = 9 = 4 + 5 \quad (a = 20)$$
- $$> b = 9 = 3 + 6 \quad (a = 18)$$
- $$b = 9 = 2 + 7 \quad (a = 14)$$
- $$b = 10 = 5 + 5 \quad (a = 25)$$
- $$> b = 10 = 4 + 6 \quad (a = 24)$$
- $$b = 10 = 3 + 7 \quad (a = 21)$$
- $$> b = 10 = 2 + 8 \quad (a = 16)$$
- $$> b = 11 = 5 + 6 \quad (a = 30)$$
- $$b = 11 = 4 + 7 \quad (a = 28)$$
- $$> b = 11 = 3 + 8 \quad (a = 24)$$
- $$> b = 11 = 2 + 9 \quad (a = 18)$$

Chúng tôi sẽ không ghi những bộ có tổng từ $$12$$ trở lên nữa, vì sau khi thêm đơn vị, chúng sẽ tăng quá.

Vì các $$C$$–bộ phải có cùng giá trị $$a$$ nên chúng ta chỉ quan tâm đến các dòng được đánh dấu bằng `>`. Hãy viết lại tất cả các $$C$$–bộ, sắp xếp theo thứ tự tăng dần của $$a$$:

- $$> b = 5 = 2 + 3 \quad (a = 6)$$
- $$> b = 6 = 6 \quad (a = 6)$$
- $$> b = 6 = 2 + 2 + 2 = 2 + 4 \quad (a = 8)$$
- $$> b = 8 = 8 \quad (a = 8)$$
- $$> b = 6 = 3 + 3 \quad (a = 9)$$
- $$> b = 9 = 9 \quad (a = 9)$$
- $$> b = 7 = 2 + 5 \quad (a = 10)$$
- $$> b = 10 = 10 \quad (a = 10)$$
- $$> b = 7 = 2 + 2 + 3 = 3 + 4 \quad (a = 12)$$
- $$> b = 8 = 2 + 6 \quad (a = 12)$$
- $$> b = 8 = 2 + 2 + 2 + 2 = 2 + 2 + 4 = 4 + 4 \quad (a = 16)$$
- $$> b = 10 = 2 + 8 \quad (a = 16)$$
- $$> b = 8 = 2 + 3 + 3 \quad (a = 18)$$
- $$> b = 9 = 3 + 6 \quad (a = 18)$$
- $$> b = 11 = 2 + 9 \quad (a = 18)$$
- $$> b = 9 = 2 + 2 + 2 + 3 = 2 + 3 + 4 \quad (a = 24)$$
- $$> b = 10 = 2 + 2 + 6 \quad (a = 24)$$
- $$> b = 10 = 2 + 3 + 5 \quad (a = 30)$$
- $$> b = 11 = 5 + 6 \quad (a = 30)$$
- $$> b = 10 = 2 + 2 + 2 + 2 + 2 = 2 + 2 + 2 + 4 = 2 + 4 + 4 \quad (a = 32)$$
- $$> b = 12 = 2 + 2 + 8 \quad (a = 32)$$
- $$> b = 10 = 2 + 2 + 3 + 3 = 3 + 3 + 4 \quad (a = 36)$$
- $$> b = 11 = 2 + 3 + 6 \quad (a = 36)$$
- $$> b = 11 = 2 + 2 + 2 + 2 + 3 = 2 + 2 + 3 + 4 = 3 + 4 + 4 \quad (a = 48)$$
- $$> b = 12 = 2 + 2 + 2 + 6 = 2 + 4 + 6 \quad (a = 48)$$
- $$> b = 11 = 2 + 3 + 3 + 3 \quad (a = 54)$$
- $$> b = 12 = 3 + 3 + 6 \quad (a = 54)$$

Chà, bây giờ bạn có thể hoàn thành câu đố như mong muốn – ví dụ: loại bỏ tất cả các lựa chọn có chứa các số hạng bằng nhau (bởi vì nếu có các số hạng như vậy, thì sau khi loại bỏ chúng, bạn sẽ nhận được một tập hợp khác, với tổng nhỏ hơn và tích nhỏ hơn). Và chúng ta có thể tính đến rằng giá trị lớn hơn của tổng $$b$$ trong một $$C$$–bộ khác tương ứng với số lượng đứa con lớn hơn. Bằng các cách khác nhau, trong số tất cả các dòng được viết ra, chỉ có hai dòng phù hợp với chúng ta:

$$\begin{aligned}
b &= 11 = 3 + 4 + 4 \quad (a = 48) \\
b &= 12 = 2 + 2 + 2 + 6 \quad (a = 48)
\end{aligned}$$

Chúng đưa đến hai $$C$$–bộ: $$12 = 1 + 3 + 4 + 4 = 2 + 2 + 2 + 6$$. Vì vậy, họ đang đi trên xe buýt số $$12$$, và nhà thông thái đầu tiên $$48$$ tuổi. Vấn đề đã được giải quyết!

Mô phỏng của lời giải cho bài toán này có thể được tìm thấy trong [4].

---

Hãy thử tự tìm hiểu điều đó với các thay đổi sau đây của đoạn đối thoại giữa hai nhà thông thái.

**1.** *(đơn giản hóa bài toán Conway, tác giả – T. Khovanova [1]).*

**A:** Tôi có một số đứa con, tuổi của mỗi đứa là một số nguyên dương và tổng của chúng bằng số của chiếc xe buýt này.

**B:** Thật thú vị! Có lẽ nếu bạn cho tôi biết số con của bạn, tôi có thể tính được tuổi của chúng?

**A:** Không, bạn không thể.

**B:** Aha! Cuối cùng, tôi tìm ra bạn có bao nhiêu con.

Hỏi xe buýt số mấy?

**2.** *(phiên bản được biết rộng rãi).*

**A:** Tôi có ba đứa con, tuổi của mỗi đứa trong chúng là một số nguyên dương, và tổng của chúng bằng số xe buýt này, còn tích bằng $$36$$.

**B:** Thế thì tôi không thể tìm ra chúng bao nhiêu tuổi!

**A:** Con gái của bạn lớn hơn tất cả các con của tôi.

**B:** Cảm ơn bạn, vậy thì tôi biết rồi.

Các con của nhà thông thái A bao nhiêu tuổi và số xe buýt lần này là bao nhiêu?

**3.** *(phiên bản của tác giả bài viết này [3]).*

**A:** Tôi có bốn người con trai, tích số tuổi của họ là $$180$$ và tổng số tuổi của họ bằng số của chiếc xe buýt này.

**B:** Không có đủ thông tin!

**A:** Con trai út của tôi rất thích ăn kem.

**B:** Cả điều đó vẫn chưa đủ.

**A:** Và hôm nay cậu cả có sinh nhật.

**B:** Cảm ơn bạn, bây giờ tôi biết chúng bao nhiêu tuổi!

Hỏi các con của nhà thông thái A bao nhiêu tuổi?

**4.** Nhà thông thái bắt gặp Alice và Bob và nói với mỗi người một số nguyên từ $$0$$ đến $$10$$ và số của hai người khác nhau một đơn vị (và họ biết điều đó). Trao đổi giữa hai người:

**Alice:** Tôi không biết số của bạn, và bạn cũng không biết số của tôi.

**Bob:** Tôi không biết số của bạn, và bạn cũng không biết số của tôi. Bây giờ bạn biết số của tôi!

Số nào đã được nói cho Bob?

## Tài liệu tham khảo

- [1] Tanya Khovanova. *Conway's Wizards*, `https://arxiv.org/abs/1210.5460`
- [2] С. Артемов, Ю. Гиматов, В. Федоров. *Задача о двух мудрецах*. — «Квант», 1971, № 3.
- [3] К. Кноп. *Задача о детях барона*. — `https://knop.livejournal.com/378468.html`
- [4] А. Перепечко. *Визуализация задачи Конвея*. — `https://kvantik.com/extra/conway-bus`
