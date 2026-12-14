---
layout: pi_article
issue_slug: "tap6-so03"
volume: 6
issue: "3"
year: 2022
slug: "dinh-ly-zeckendorf-va-ung-dung-vao-ao-thuat"
section: "Quán Toán"
title: "Định lý Zeckendorf và ứng dụng vào ảo thuật"
author: "Bùi Văn Biên"
pages: "12–14"
lang: vi
permalink: /pi/tap6-so03/dinh-ly-zeckendorf-va-ung-dung-vao-ao-thuat/
---

*Bùi Văn Biên* (Nice, Cộng hòa Pháp)

Toán học là môn học đòi hỏi nhiều năng lực nhưng lại rất cần thiết cho tất cả mọi người. Tuy nhiên, nhiều học sinh cảm thấy căng thẳng khi học Toán, thậm chí sợ và chán ghét môn học này. Sở dĩ vậy là bởi vì bộ môn Toán được giảng dạy ở nhà trường chưa chỉ ra cho học sinh những vẻ đẹp, những ứng dụng trong cuộc sống và những điều thú vị khác của Toán học để từ đó mà yêu thích Toán. Trong bài viết này, bạn đọc sẽ khám phá sự thú vị của Toán học thông qua trò chơi đoán số dựa trên khai triển Zeckendorf của một số tự nhiên dương theo những số hạng của dãy số Fibonacci mà ta nhắc lại ở dưới đây.

## Dãy số Fibonacci

Dãy số Fibonacci, được Fibonacci, một nhà toán học người Ý, đưa ra vào năm 1202 trong cuốn sách *Liber Abacci*. Dãy số Fibonacci xuất phát từ bài toán số con thỏ – một trong hai bài toán mẫu mực trong cuốn *Liber Abacci* dẫn tới việc khảo sát dãy số Fibonacci. Bài toán số con thỏ được phát biểu như sau:

> *“Một đôi thỏ (gồm một thỏ đực và một thỏ cái) không sinh cho đến khi chúng đủ 2 tháng tuổi. Sau khi đủ 2 tháng tuổi, mỗi đôi thỏ sinh một đôi thỏ con (gồm một thỏ đực và một thỏ cái) mỗi tháng. Hỏi sau $$n$$ tháng có bao nhiêu đôi thỏ, nếu đầu năm (tháng Giêng) có một đôi thỏ sơ sinh?”*

![Cây sinh sản thỏ Fibonacci từ tháng 1 đến tháng 6.](/public/pi/tap6-so03/figures/03-cay-tho-fibonacci.svg)

Trong hình vẽ trên, ta quy ước:
- Cặp thỏ nâu là cặp thỏ có độ tuổi 1 tháng.
- Cặp thỏ xanh là cặp thỏ có khả năng sinh sản.

Nhìn vào hình vẽ trên ta nhận thấy:
- Tháng Giêng và tháng Hai: Chỉ có $$1$$ đôi thỏ.
- Tháng Ba: đôi thỏ này sẽ đẻ ra một đôi thỏ con, do đó trong tháng này có $$2$$ đôi thỏ.
- Tháng Tư: chỉ có đôi thỏ ban đầu sinh con nên đến thời điểm này có $$3$$ đôi thỏ.
- Tháng Năm: có hai đôi thỏ (đôi thỏ đầu và đôi thỏ được sinh ra ở tháng Ba) cùng sinh con nên ở tháng này có $$2 + 3 = 5$$ đôi thỏ.
- Tháng Sáu: có ba đôi thỏ (2 đôi thỏ đầu và đôi thỏ được sinh ra ở tháng Tư) cùng sinh con nên ở tháng này có $$3 + 5 = 8$$ đôi thỏ.

Tổng quát, nếu gọi $$F_n$$ là số đôi thỏ ở tháng thứ $$n$$ (với $$F_1 = 1, F_2 = 1$$), thì số đôi thỏ ở tháng thứ $$n + 1$$ bằng số đôi thỏ ở tháng thứ $$n$$ cộng với số đôi thỏ con mới sinh ra (bằng số đôi thỏ đã có từ tháng thứ $$n - 1$$). Do đó ta có công thức truy hồi:

$$F_{n+1} = F_n + F_{n-1} \quad \text{với mọi } n \ge 2.$$

Dãy số $$1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, \dots$$ được gọi là **dãy số Fibonacci**.

## Định lý Zeckendorf

Vào năm 1972, bác sĩ kiêm nhà toán học nghiệp dư người Bỉ Édouard Zeckendorf đã công bố một định lý thú vị về cách biểu diễn các số nguyên dương theo các số Fibonacci:

**Định lý Zeckendorf.** *Mọi số nguyên dương $$n$$ đều có thể biểu diễn một cách duy nhất thành tổng của một hay nhiều số Fibonacci phân biệt sao cho trong tổng đó không có hai số Fibonacci liên tiếp nào cùng xuất hiện.*

Biểu diễn này được gọi là **biểu diễn Zeckendorf** (hay biểu diễn theo cơ số Fibonacci) của số $$n$$. Chẳng hạn:
- $$4 = 3 + 1 = F_4 + F_2$$
- $$6 = 5 + 1 = F_5 + F_2$$
- $$32 = 21 + 8 + 3 = F_8 + F_6 + F_4$$
- $$100 = 89 + 8 + 3 = F_{11} + F_6 + F_4$$.

Chú ý rằng nếu bỏ điều kiện "không có hai số Fibonacci liên tiếp" thì biểu diễn không còn duy nhất, chẳng hạn $$32 = 21 + 8 + 2 + 1$$ hoặc $$32 = 13 + 8 + 5 + 3 + 2 + 1$$. Chính điều kiện không có hai số Fibonacci liên tiếp đảm bảo tính duy nhất của phép phân tích!

## Trò chơi ảo thuật với 10 lá bài ma thuật

Ta có thể dùng Định lý Zeckendorf để thực hiện một màn ảo thuật đoán số từ $$1$$ đến $$100$$. Dụng cụ duy nhất mà bạn cần chính là **10 lá bài ma thuật**, được tạo ra dựa trên biểu diễn duy nhất của một số tự nhiên dương theo cơ số Fibonacci.

### Các bước tiến hành trò chơi
- **Bước 1:** Yêu cầu người chơi nghĩ tới một số bất kỳ trong khoảng từ $$1$$ tới $$100$$. Có thể yêu cầu người chơi ghi số đó lên một mảnh giấy và giấu kín.
- **Bước 2:** Đưa cho người chơi xem lần lượt từng lá bài ma thuật, với mỗi lá bài đưa ra, ảo thuật gia sẽ hỏi người chơi xem có số mà họ nghĩ tới ở trong đó hay không.
- **Bước 3:** Giả bộ suy nghĩ, diễn trò rồi thông báo cho người chơi biết số họ đã chọn sau đó yêu cầu người chơi lật mảnh giấy đã viết.

Tưởng tượng rằng người chơi chọn số $$32$$, sau khi xem qua 10 lá bài ma thuật thì ta thấy có 3 lá bài chứa số $$32$$ (là các lá bài bắt đầu bằng số $$3$$, số $$8$$ và số $$21$$).

![Ba lá bài ma thuật có chứa số 32.](/public/pi/tap6-so03/figures/03-la-bai-ma-thuat.svg)

Dựa trên ba lá bài ma thuật trên, ảo thuật gia có thể tìm ra số ban đầu người chơi đã nghĩ là $$32$$. Theo các bạn ảo thuật gia đã làm thế nào?

### Lời giải đáp của trò chơi

Để tìm được đáp án $$32$$ như trong ví dụ trên, ảo thuật gia đã làm một thao tác rất đơn giản, đó là **cộng ba số ngoài cùng bên trái của hàng đầu tiên của ba lá bài ma thuật trên với nhau**:

$$3 + 8 + 21 = 32.$$

Những lá bài ma thuật được tạo thành bằng cách áp dụng định lý Zeckendorf. Nếu để ý, bạn đọc sẽ thấy ngay rằng những số ngoài cùng bên trái của hàng đầu tiên là những số đầu tiên trong dãy Fibonacci:

$$F_2 = 1, \quad F_3 = 2, \quad F_4 = 3, \quad F_5 = 5,$$

$$F_6 = 8, \quad F_7 = 13, \quad F_8 = 21,$$

$$F_9 = 34, \quad F_{10} = 55, \quad F_{11} = 89.$$

Vì tất cả các số tự nhiên từ $$1$$ tới $$100$$ đều được biểu diễn một cách duy nhất thành tổng của những số trên, nên mỗi số tự nhiên lớn hơn (hoặc bằng) $$1$$ và nhỏ hơn (hoặc bằng) $$100$$ đều xuất hiện trong một tổ hợp duy nhất của những lá bài ma thuật trên. Ví dụ như số $$32$$ chỉ xuất hiện trong ba lá bài bắt đầu bằng những số $$3, 8, 21$$.

### Cách tự làm 10 lá bài ma thuật

- Trên 10 lá bài trống, ta viết lần lượt các số $$1, 2, 3, 5, 8, 13, 21, 34, 55, 89$$ ở góc trên cùng bên trái mỗi lá.
- Với những số nhỏ hơn (hoặc bằng) $$100$$, ta biểu diễn một cách duy nhất số đó theo cơ số Fibonacci (biểu diễn Zeckendorf), rồi viết số đó lên những lá bài tương ứng. Ta bắt đầu bằng số $$4$$, có biểu diễn duy nhất theo cơ số Fibonacci là $$1 + 3$$, nên ta ghi số $$4$$ lên những lá bài bắt đầu bằng số $$1$$ và $$3$$. Tiếp theo là số $$6$$, vì biểu diễn duy nhất theo cơ số Fibonacci là $$1 + 5$$ nên ta ghi số $$6$$ lên những lá bài bắt đầu bởi những số $$1$$ và $$5$$. Tiếp tục thao tác trên với những số $$7, 9, 10, \dots, 100$$ ta thu được 10 lá bài ma thuật hoàn chỉnh.

Đến đây chắc bạn đọc cũng thấy Toán học thật thú vị phải không nào? Đã đến lúc bạn phải sử dụng khả năng ảo thuật của mình để gây sửng sốt cho người chơi rồi!

## Tài liệu tham khảo

1. Dãy Fibonacci – Wikipedia tiếng Việt.
2. `https://blogdemaths.wordpress.com/2013/01/13/un-tour-de-magie-mathematique/`
3. Fibonacci Coding and a Card Trick &#124; Teachers of India.
