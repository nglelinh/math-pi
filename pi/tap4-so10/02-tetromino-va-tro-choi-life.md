---
layout: pi_article
issue_slug: "tap4-so10"
volume: 4
issue: 10
year: 2020
slug: "tetromino-va-tro-choi-life"
section: "Quán Toán"
title: "Têtrôminô và trò chơi Life"
pages: "10-11"
lang: vi
permalink: /pi/tap4-so10/tetromino-va-tro-choi-life/
---

*Xem bài “Trò chơi Life”, Pi tập 4 số 9, tháng 9 – 2020.*

Có lẽ hầu hết mọi độc giả đều biết trò chơi xếp gạch Tetris, một trò chơi nổi tiếng là dễ gây nghiện. Nó sử dụng các viên gạch có dạng là các têtrôminô.

Trong trò chơi Tetris, mục tiêu là xóa càng nhiều dòng càng tốt bằng cách xếp chồng các viên gạch têtrôminô theo đúng cách. Sự hấp dẫn và gây nghiện của Tetris nằm ở sự cân bằng giữa tính đơn giản và tính đa dạng của các viên gạch: sử dụng các quân đaminô có ít ô hơn sẽ khiến trò chơi trở nên quá dễ dàng còn nếu sử dụng những quân đaminô có nhiều ô hơn sẽ khiến trò chơi trở nên quá khó khăn.

Có bảy loại gạch têtrôminô trong trò chơi Tetris là:

![Bảy loại gạch têtrôminô trong Tetris](/public/pi/tap4-so10/figures/fig09-tetris-7-tetrominoes.svg)

Lưu ý rằng có các viên gạch chỉ đơn giản là đối xứng của nhau: như viên gạch xanh lam và viên gạch màu cam, cũng như các viên màu đỏ và màu xanh lá cây.

Đối với mục đích của chúng ta là xem xét sự biến đổi của các quân têtrôminô trong trò chơi *Life* thì những viên gạch đối xứng nhau như vậy là tương đương, bởi vì việc lấy đối xứng toàn bộ lưới không thực sự tạo ra sự khác biệt về cách trò chơi *Life* diễn ra. Do đó, với trò chơi *Life* của chúng ta thì chỉ có năm loại têtrôminô khác nhau là:

![Năm loại têtrôminô khác nhau trong trò chơi Life: I, S, T, L và O](/public/pi/tap4-so10/figures/fig10-life-5-tetrominoes.svg)

Ta sẽ đặt tên chúng dựa theo hình dạng của chúng, từ trái sang phải là **I**, **S**, **T**, **L** và **O**.

Vậy chúng ta còn chờ đợi gì nữa? Chúng ta hãy cùng nhau xem xét các hành vi của từng quân têtrôminô trên nhé.

## Têtrôminô O

Loại têtrôminô đầu tiên chúng ta kiểm tra là loại **O**, nghĩa là các hình vuông kích thước $$2 \times 2$$. Hành vi của quân têtrôminô này rất đơn giản, bạn bắt đầu với lưới:

![Têtrôminô O trên lưới](/public/pi/tap4-so10/figures/fig11-tetromino-o.svg)

Đây là một *tĩnh vật*, nghĩa là nó sẽ không biến đổi hình dáng mà mãi như vậy, chỉ vậy thôi. Không có gì khác để nói về hành vi của quân têtrôminô **O**, ngoài việc đó là một ví dụ hiếm hoi về các quân đaminô tĩnh vật trong trò chơi *Life*.

## Têtrôminô I, L và S

Sau đây là cách mà quân têtrôminô **I** phát triển trong trò chơi *Life*:

![Quá trình phát triển của têtrôminô I thành tổ ong](/public/pi/tap4-so10/figures/fig12-tetromino-i.svg)

Hình trên là tĩnh vật thứ hai của chúng ta, đó là hình dạng phổ biến thứ hai và nó thường được gọi là *tổ ong*. Cũng giống như các hình vuông $$2 \times 2$$, ta thường gặp phải tổ ong trong trò chơi *Life*.

Hai têtrôminô khác cũng phát triển thành tổ ong trong trò chơi *Life*, đó là các quân **L** và **S**. Đầu tiên chúng ta hãy quan sát sự phát triển của **L** nhé:

Sau bước đầu tiên, quân **L** trở thành quân **Z**, chỉ đơn thuần là phiên bản đối xứng của **S**; sau bước thứ hai, chúng ta gặp một hình gần giống với quân **O**, chính xác là một khối đặc $$2 \times 3$$; và sau bước thứ ba, hình này biến thành tổ ong:

![Quá trình phát triển của têtrôminô L qua quân Z và khối 2x3 thành tổ ong](/public/pi/tap4-so10/figures/fig13-tetromino-l.svg)

Hành vi của **L** là như thế đó.

Hành vi của quân **S** có liên quan mật thiết đến **L**. Nó bắt đầu như sau, sau đó trở thành khối đặc $$3 \times 2$$, và rồi biến thành tổ ong và giữ nguyên hình dạng này:

![Quá trình phát triển của têtrôminô S qua khối 3x2 thành tổ ong](/public/pi/tap4-so10/figures/fig14-tetromino-s.svg)

Thật ngạc nhiên khi ba trong số năm loại têtrôminô biến thành tổ ong. Nhưng hành vi của loại cuối cùng, têtrôminô **T**, là thú vị nhất.

## Têtrôminô T

Hành vi của **T** là thú vị nhất trong số các têtrôminô. Phải mất chín bước để **T** trở nên ổn định với một mô hình lặp lại và bản thân mô hình đó khá tuyệt. Việc mô tả cách **T** tiến triển trong trò chơi *Life* là một việc khó thực hiện bằng tay, nhưng có rất nhiều chương trình máy tính mà bạn có thể sử dụng thực hiện điều này. Cách **T** phát triển trong trò chơi *Life* được thể hiện trong hình dưới đây.

![Quá trình phát triển của têtrôminô T qua các bước tạo thành đèn giao thông](/public/pi/tap4-so10/figures/fig15-tetromino-t.svg)

Như bạn có thể thấy, sau chín bước, **T** trở thành một nhóm gồm bốn bộ *đèn nhấp nháy* – đó là các quân triminô thẳng và chúng là các *bộ dao động* chu kỳ $$2$$. Các nhóm bốn dao động hoặc tĩnh vật rất phổ biến trong trò chơi *Life* – nhóm bốn dao động phổ biến nhất là nhóm này, nhóm bốn bộ đèn nhấp nháy thường được gọi là *đèn giao thông*.
