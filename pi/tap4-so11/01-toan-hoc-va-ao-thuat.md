---
layout: pi_article
issue_slug: "tap4-so11"
volume: 4
issue: 11
year: 2020
slug: "toan-hoc-va-ao-thuat"
section: "Toán học và Cuộc sống"
title: "Toán học và ảo thuật"
author: "Nguyễn Hùng Sơn (Đại học Tổng hợp Vác-sa-va)"
pages: "2-5"
lang: vi
permalink: /pi/tap4-so11/toan-hoc-va-ao-thuat/
---

*Hãy tưởng tượng chúng ta đang có mặt tại buổi biểu diễn của một nhà ảo thuật nổi tiếng. Ông rút trong túi ra một bộ bài gồm $$32$$ quân và mời $$5$$ người bất kỳ lên tham gia biểu diễn và ngồi ở $$5$$ cái ghế đã được chuẩn bị sẵn. Trước tiên ông mời một khán giả lên tráo bài (bốc một phần trên của bộ bài và cho xuống dưới bộ bài). Sau đó ông chia cho $$5$$ người chơi $$5$$ quân bài liên tiếp và đề nghị họ phải nhìn kỹ quân bài của mình nhưng giấu kín không cho ai biết. Nhà ảo thuật nói với $$5$$ người chơi:*

– *Đề nghị các bạn chỉ dùng thần giao cách cảm để gửi cho tôi thông tin về con bài của các bạn.*

*Một lúc sau nhà ảo thuật lại nói:*

– *Ở đây có quá nhiều người nên tôi không thể phân biệt được các thông tin mà các bạn gửi cho tôi. Bây giờ tôi đề nghị những bạn đang cầm các quân bài màu đỏ hãy đứng lên và thử truyền tin cho tôi một lần nữa.*

*Lúc này có $$2$$ người ngồi đầu dãy đứng lên và chỉ sau vài giây nhà ảo thuật đã đọc các lá bài của $$2$$ người đó là $$\heartsuit 8$$ và $$\diamondsuit A$$. Ông còn đọc được chính xác các lá bài (màu đen) của $$3$$ người đang ngồi.*

*Trò ảo thuật này hoàn toàn không cần đánh dấu bài, không cần cài người quen vào các người chơi hoặc các khả năng phi thường nào hết. Chúng ta hãy tìm hiểu lý thuyết toán học ẩn đằng sau trò ảo thuật này.*

## Dãy số De Bruijn

Một số bạn có thể đã đoán ra rằng chìa khóa là các quân bài được sắp xếp theo thứ tự đặc biệt. Tuy nhiên, điều này không giải thích làm thế nào nhà ảo thuật có thể đọc tên chính xác năm quân bài trên cơ sở thông tin về màu sắc của chúng. Để giải quyết điều đó, chúng ta phải tìm hiểu một khái niệm “huyền bí”, được gọi là các *dãy số De Bruijn*.

Trước hết chúng ta hãy nhắc lại một số định nghĩa cơ bản sau đây. Dãy số nhị phân (dãy nhị phân) là các dãy chỉ chứa $$2$$ ký tự duy nhất là $$0$$ và $$1$$. Mỗi số hạng của dãy nhị phân ta sẽ gọi là bít. Một dãy số gồm $$n$$ bít liên tiếp của một dãy $$A = (a_n)$$ cho trước sẽ được gọi là *dãy con có độ dài $$n$$* của dãy $$A$$. Dãy số hữu hạn $$A = (a_1, \dots, a_k)$$ được gọi là *dãy vòng* nếu các bít của nó được đặt lên một đường tròn như trong Hình 1.

![Hình 1: Dãy vòng A = (1010000110010111)](/public/pi/tap4-so11/figures/fig01-de-bruijn-cycle.svg)

*Hình 1: Dãy vòng $$A = (1010000110010111)$$.*

**Định nghĩa 1 (dãy số De Bruijn bậc $$n$$).** *Dãy số nhị phân $$B(n)$$ được gọi là dãy số De Bruijn bậc $$n$$ nếu mọi dãy nhị phân độ dài $$n$$ đều xuất hiện đúng một lần trong dãy vòng $$B(n)$$ (ở dạng một liên tiếp có độ dài $$n$$).*

Ví dụ $$B(2) = (0011)$$ vì mọi dãy nhị phân có độ dài $$2$$ đều xuất hiện trong dãy vòng $$B(2)$$. Ta cũng dễ dàng kiểm tra rằng $$B(3) = 01000111$$. Chúng ta dễ dàng nhận ra rằng dãy số De Bruijn bậc $$n$$ chứa đúng $$2^n$$ bít.

Bạn đọc có thể tham khảo thêm các thông tin về dãy De Bruijn cũng như thuật toán xây dựng dãy $$B(n)$$ với mọi giá trị của $$n$$ tại trang web [1] hoặc bài “Dãy số De Bruijn” Pi số này.

## Cơ sở toán học

Các nhà ảo thuật thực sự không bao giờ tiết lộ bí quyết của họ. May mắn thay cho bạn đọc, tôi không phải là một nhà ảo thuật mà là một nhà toán học, vì vậy nhiệm vụ của tôi là phải tiết lộ bí mật cho bạn. Trong trò ảo thuật này, chúng ta sẽ sử dụng một dãy số De Bruijn $$B(5)$$. Dãy số đó như sau:

$$B(5) = 00001001011001111100011011101010.$$

Có một cách đơn giản để tạo ra dãy này như sau: chúng ta bắt đầu với $$5$$ bít $$00001$$ và bít tiếp theo được tính bằng cách cộng bít thứ nhất và bít thứ ba (modulo $$2$$): $$0 + 0$$, ta được $$0$$. Chúng ta thêm kết quả vào cuối dãy, và nhận được $$000010$$. Sau đó chúng ta di chuyển sang phải, nghĩa là chúng ta quên bít ở đầu và lặp lại bước này (tức là ta xét dãy con gồm $$5$$ bít cuối cùng $$00010$$). Tương tự như trước, chúng ta cộng bít thứ nhất và bít thứ ba (modulo $$2$$): $$(0 + 0) \bmod 2 = 0$$, sau đó thêm bít này vào cuối dãy. Sau bước này, dãy số có dạng $$0000100$$. Chúng ta chuyển sang bên phải một lần nữa (tức là chúng ta bỏ qua hai bít đầu tiên), vì vậy chúng ta xét dãy $$5$$ bít cuối $$00100$$. Lần này, tính tổng modulo $$2$$ của bít đầu tiên và thứ ba chúng ta nhận được $$1$$. Sau khi thêm bít này vào cuối dãy ta được $$00001001$$. Tiến hành theo cách này, chúng ta sẽ có được dãy nhị phân De Bruijn bậc $$5$$ như đã viết ở trên. Chính xác hơn, dãy $$B(5) = a_1 a_2 \dots a_{32}$$ thỏa mãn tính chất truy hồi như sau:

$$a_1 a_2 a_3 a_4 a_5 = 00001,$$

$$a_k \equiv a_{k-5} + a_{k-3} \pmod{2} \text{ với } k = 6, \dots, 32.$$

Để sử dụng dãy $$B(5)$$ cho trò ảo thuật, mỗi quân bài trong bộ bài $$32$$ quân sẽ được mã hóa bằng một dãy nhị phân $$abcde$$ có chiều dài bằng $$5$$ theo nguyên tắc: dùng $$2$$ bít đầu tiên $$(ab)$$ để mã hóa bốn chất $$\heartsuit, \diamondsuit, \clubsuit, \spadesuit$$ (cơ, rô, nhép, bích) và dùng $$3$$ bít tiếp theo $$(cde)$$ để mã hóa giá trị của quân bài: át (một), $$2, 3, 4, 5, 6, 7, 8$$ như trong Hình 2. Bạn đọc có thể nhận thấy rằng $$(cde)$$ chính là $$3$$ chữ số cuối của các số từ $$1$$ đến $$8$$ khi chúng được viết ở dạng nhị phân.

| | $$\spadesuit$$ | $$\clubsuit$$ | $$\diamondsuit$$ | $$\heartsuit$$ |
| :--- | :---: | :---: | :---: | :---: |
| $$ab =$$ | `00` | `01` | `10` | `11` |

| | A | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$cde =$$ | `001` | `010` | `011` | `100` | `101` | `110` | `111` | `000` |

*Hình 2: Cách mã hóa chuỗi nhị phân gồm 5 bít $$abcde$$ bằng các lá bài.*

Ta cũng biết rằng nếu ký hiệu $$B(5) = a_1 a_2 \dots a_{32}$$ thì các dãy con dạng $$a_k a_{k+1} a_{k+2} a_{k+3} a_{k+4}$$ của $$B(5)$$ (với $$k = 1, 2, \dots, 32$$, và $$a_{33} = a_1, a_{34} = a_2, \dots$$) tạo thành tập hợp tất cả $$32$$ dãy nhị phân có độ dài bằng $$5$$. Chúng ta để ý rằng nếu tương ứng với bít $$a_k$$ tại vị trí thứ $$k$$ của dãy $$B(5)$$ ta đặt quân bài có mã số là $$a_k a_{k+1} a_{k+2} a_{k+3} a_{k+4}$$ thì ta sẽ được một cách sắp xếp các quân bài như ở Hình 3.

Cách sắp xếp bài như thế này thỏa mãn đồng thời $$2$$ điều kiện:

1. Các quân bài màu đỏ luôn ở vị trí tương ứng với bít có giá trị bằng $$1$$, các quân đen ở các bít có giá trị bằng $$0$$.
2. Chỉ cần biết $$5$$ bít là chúng ta biết chính xác vị trí của chúng ở trong dãy De Bruijn.

| 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 1 | 1100... |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$\spadesuit A$$ | $$\spadesuit 2$$ | $$\spadesuit 4$$ | $$\clubsuit A$$ | $$\diamondsuit 2$$ | $$\spadesuit 5$$ | $$\clubsuit 3$$ | $$\diamondsuit 6$$ | $$\clubsuit 4$$ | $$\heartsuit A$$ | $$\diamondsuit 3$$ | $$\spadesuit 7$$ | $$\clubsuit 7$$ | $$\heartsuit 7$$ | $$\heartsuit 6$$ | $$\heartsuit 4$$ | |
| **1** | **1** | **0** | **0** | **0** | **1** | **1** | **0** | **1** | **1** | **1** | **0** | **1** | **0** | **1** | **0** | **0000...** |
| $$\heartsuit 8$$ | $$\diamondsuit A$$ | $$\spadesuit 3$$ | $$\spadesuit 6$$ | $$\clubsuit 5$$ | $$\heartsuit 3$$ | $$\diamondsuit 7$$ | $$\clubsuit 6$$ | $$\heartsuit 5$$ | $$\heartsuit 2$$ | $$\diamondsuit 5$$ | $$\clubsuit 2$$ | $$\diamondsuit 4$$ | $$\clubsuit 8$$ | $$\diamondsuit 8$$ | $$\spadesuit 8$$ | |

*Hình 3: Cách biểu diễn dãy $$B(5)$$ bằng 32 quân bài.*

## Vén màn bí mật

Đến đây thì có lẽ bạn đọc đã biết toàn bộ nền tảng của điều kỳ diệu là gì. Chúng ta hãy phân tích lại một lần nữa trò ảo thuật được giới thiệu ở đầu bài báo: có $$5$$ người chơi, hai người đầu tiên có quân bài màu đỏ, ba người còn lại có quân bài màu đen. Chúng ta sẽ ghi lại màu đỏ là $$1$$, màu đen là $$0$$, và vì vậy, chúng ta nhận được dãy nhị phân $$11000$$. Dãy này chính là mã số nhị phân của quân bài trong tay người đầu tiên: $$11$$ có nghĩa là đó là con cơ, còn $$3$$ bít $$000$$ ở cuối có nghĩa là số $$8$$. Quân bài trong tay người đầu tiên chính là $$\heartsuit 8$$.

Để tìm ra con bài trong tay người thứ hai là gì, chúng ta cộng các bít đầu tiên và thứ ba theo modulo $$2$$ ($$1 + 0 = 1$$), và ghi vào cuối dãy. Dãy số gồm $$5$$ bít cuối cùng của chúng ta hiện nay là $$10001$$. Mã $$10$$ là rô, trong khi $$001$$ có nghĩa là $$A$$. Vì vậy, người chơi ở vị trí thứ hai đang giữ trong tay con $$\diamondsuit A$$.

Tiếp tục cách này, chúng ta sẽ thấy rằng ba con bài của $$3$$ người tiếp theo sẽ lần lượt là: $$\spadesuit 3, \spadesuit 6, \clubsuit 5$$.

Bạn hãy thử tập làm và biểu diễn trò ảo thuật này cho bạn bè và người thân của mình!

## Các ứng dụng khác

Ảo thuật không phải là lĩnh vực duy nhất trong các ứng dụng của dãy số De Bruijn. Một số tính chất quan trọng của các dãy số De Bruijn như “không có dãy con nào xuất hiện nhiều lần” khiến cho chúng trở nên cực kỳ hữu ích trong việc phát triển mã hóa. Lưu ý rằng mọi dãy con có độ dài $$k$$ đều tương ứng với một ký tự khác nhau của thông điệp được mã hóa! Đây chính là cơ hội để những người làm bảo mật có thể sử dụng trong việc mã hóa văn bản.

Ma trận De Bruijn là một cách mở rộng của dãy De Bruijn cho bảng hai chiều và đã được sử dụng rộng rãi trong ngành *Computer Vision* (thị giác máy tính). Hãy tưởng tượng một robot công nghiệp di chuyển trên hành lang theo các hướng khác nhau. Tuy nhiên, chúng ta muốn robot có thể xác định chính xác vị trí của nó. Một nhà toán học nhận thấy rằng có thể coi mặt phẳng dưới robot như là ma trận De Bruijn. Nhờ tính chất: mỗi ma trận con chỉ xuất hiện duy nhất một lần, robot có thể xác định chính xác vị trí của nó. Cũng dựa trên nguyên tắc này, công ty Anoto đã thiết kế và đưa ra thị trường một cây bút kỹ thuật số. Để có thể sử dụng nó, bạn cần một tờ giấy đặc biệt được in với các chấm sao cho chúng tạo thành ma trận De Bruijn. Máy ảnh được đặt ở đầu cây bút sẽ đọc cửa sổ của ma trận xung quanh đầu bút và trên cơ sở này có thể xác định vị trí của nó trên một trang giấy.

Chính vì các ứng dụng thực tế kể trên và do tính chất độc đáo của chúng, các bài toán liên quan đến dãy và ma trận De Bruijn cũng là chủ đề của nhiều nghiên cứu lý thuyết.

### Tài liệu

1. [https://en.wikipedia.org/wiki/De_Bruijn_sequence](https://en.wikipedia.org/wiki/De_Bruijn_sequence)
2. Dãy De Bruijn, Tạp chí Pi số này.

## Nicolaas Govert De Bruijn

Ông Nicolaas Govert (Dick) De Bruijn (sinh ngày 9 tháng 7 năm 1918, mất ngày 17 tháng 2 năm 2012) là một nhà toán học người Hà Lan, được biết đến bởi nhiều đóng góp trong các lĩnh vực giải tích, lý thuyết số, tổ hợp và logic.

Ông sinh ra ở Den Haag [La Hay], nhận bằng thạc sĩ toán học tại Đại học Leiden vào năm 1941. Ông bảo vệ tiến sĩ năm 1943 ở Vrije Universiteit Amsterdam (Đại học Tổng hợp Tự do Amsterdam) với luận án nhan đề *“Over modulaire vormen van meer veranderlijken”* (tiếng Hà Lan, tạm dịch: *Về các dạng modular nhiều biến*).

De Bruijn bắt đầu sự nghiệp nghiên cứu và giảng dạy của mình tại Đại học Amsterdam, nơi ông là giáo sư toán học từ năm 1952 đến năm 1960. Năm 1960 ông chuyển đến trường Đại học Kỹ thuật Eindhoven và làm giáo sư toán học ở đó cho đến lúc nghỉ hưu vào năm 1984.

Vào năm 1957 ông được bầu làm thành viên của Viện hàn lâm Khoa học và Nghệ thuật Hoàng gia Hà Lan. Ông được phong danh hiệu “Hiệp sĩ Sư tử” của Hà Lan.
