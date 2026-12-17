---
layout: pi_article
issue_slug: "tap4-so12"
volume: 4
issue: 12
year: 2020
slug: "meo-dem-hinh-dem-hinh-chu-nhat-va-hinh-vuong-phan-i"
section: "Toán của Bi"
title: "“Mẹo” đếm hình: Đếm hình chữ nhật và hình vuông (Phần I)"
author: "Nguyễn Thị Nhung (Đại học Thăng Long)"
pages: "12-16"
lang: vi
permalink: /pi/tap4-so12/meo-dem-hinh-dem-hinh-chu-nhat-va-hinh-vuong-phan-i/
---

Xin chào các bạn nhỏ! Tiếp theo hai phần về đếm tam giác trong các số trước, chúng ta đến với phần đếm hình vuông và hình chữ nhật. Giống như phần Đếm tam giác, trong phần này chúng ta cùng nhau khám phá ra những “câu thần chú” khi thực hiện những nhiệm vụ về đếm hình. Có thể một số bạn sẽ băn khoăn tự hỏi, chúng ta có rất nhiều con đường, trên mỗi con đường ấy lại có nhiều nhiệm vụ, mỗi nhiệm vụ lại đưa ra nhiều “câu thần chú”, vậy là có bao nhiêu “câu thần chú” cần phải ghi nhớ! Thế thì cũng mệt thật! Thực ra học toán cũng như học nhiều môn học khác, chúng ta thường chỉ cần trong tay những “câu thần chú” cơ bản nhất, khi gặp một nhiệm vụ phức tạp, chúng ta sẽ tách nó thành những nhiệm vụ đơn giản mà ta đã biết cách giải quyết. Trong bài đếm hình này, ngoài việc tìm ra những “câu thần chú” về đếm hình vuông và hình chữ nhật, chúng ta sẽ cùng nhau xem xét cách đưa một bài toán đếm phức tạp về những bài toán đếm đơn giản hơn mà có thể giải quyết nhờ những “câu thần chú” đã biết nhé.

Trước hết, chúng ta giới thiệu một vài tên gọi sẽ dùng chung trong các phần dưới đây.

Cho $$m$$ và $$n$$ là các số tự nhiên khác $$0$$. Ta gọi

– **Hình chữ nhật đơn** là hình chữ nhật không chứa hình chữ nhật nào bên trong; **hình vuông đơn** là hình vuông không chứa hình vuông nào bên trong;

– **Hình chữ nhật dòng (cột) kích thước $$n$$** là hình chữ nhật tạo từ $$n$$ hình chữ nhật giống hệt nhau xếp trên cùng một dòng (cột);

– **Hình chữ nhật kích thước $$m \times n$$** là hình chữ nhật gồm $$m$$ hình chữ nhật dòng kích thước $$n$$ xếp chồng lên nhau;

– **Hình vuông cạnh $$n$$** là hình vuông gồm $$n$$ dòng, mỗi dòng gồm $$n$$ hình vuông giống hệt nhau.

Ví dụ như trong các hình dưới đây.

- Hình A là hình chữ nhật dòng kích thước $$3$$;
- Hình B là hình chữ nhật cột kích thước $$4$$;
- Hình C là hình chữ nhật kích thước $$3 \times 4$$;
- Hình D là hình vuông cạnh $$3$$.

![Hình A, Hình B, Hình C, Hình D](/public/pi/tap4-so12/figures/fig05-hcn-abcd.svg)

Bây giờ, chúng ta sẽ khởi động bằng nhiệm vụ đếm hình chữ nhật.

## Bài toán 1. Đếm hình chữ nhật trong hình chữ nhật (HCN) kích thước $$m \times n$$

Đầu tiên, ta sẽ xem xét bài toán đếm số hình chữ nhật trong một hình chữ nhật dòng kích thước $$n$$ qua ví dụ sau.

**Ví dụ 1.** *Hãy đếm xem có bao nhiêu hình chữ nhật trong các hình dưới đây.*

![Hình 1, Hình 2, Hình 3](/public/pi/tap4-so12/figures/fig06-hcn-ex1.svg)

**Lời giải.** Theo cách gọi ở trên, Hình 1 là hình chữ nhật đơn hay hình chữ nhật dòng kích thước $$1$$, còn Hình 2 và Hình 3 lần lượt là hình chữ nhật dòng kích thước $$2$$ và kích thước $$3$$.

Như đã quen thuộc từ các bài toán đếm hình trong Phần 1, bằng cách liệt kê thông thường theo các cách kết hợp hình chữ nhật đơn, hình chữ nhật dòng kích thước $$2$$ và $$3$$, ta có bảng sau.

| Loại HCN | Hình 1 (Liệt kê) | Hình 1 (Số lượng) | Hình 2 (Liệt kê) | Hình 2 (Số lượng) | Hình 3 (Liệt kê) | Hình 3 (Số lượng) |
| :--- | :--- | :---: | :--- | :---: | :--- | :---: |
| HCN đơn | $$(1)$$ | $$1$$ | $$(1), (2)$$ | $$2$$ | $$(1), (2), (3)$$ | $$3$$ |
| HCN dòng kích thước $$2$$ | | | $$(1+2)$$ | $$1$$ | $$(1+2), (2+3)$$ | $$2$$ |
| HCN dòng kích thước $$3$$ | | | | | $$(1+2+3)$$ | $$1$$ |
| **Tổng** | | $$1$$ | | $$3 = 2 + 1$$ | | $$6 = 3 + 2 + 1$$ |

Từ đó, ta có

Hình 1: Hình chữ nhật dòng kích thước $$1$$: có $$1$$ hình chữ nhật;

Hình 2: Hình chữ nhật dòng kích thước $$2$$: có $$1 + 2 = 3$$ hình chữ nhật;

Hình 3: Hình chữ nhật dòng kích thước $$3$$: có $$1 + 2 + 3 = 6$$ hình chữ nhật.

Từ các kết quả trong Ví dụ 1, chúng ta dễ dàng tìm ra quy luật đếm số hình chữ nhật trong hình chữ nhật dòng phải không các bạn? Quy tắc rút ra trong trường hợp này như sau.

> **Quy tắc 1.** *Số hình chữ nhật trong một hình chữ nhật dòng kích thước $$n$$ bằng*
>
> $$1 + 2 + \dots + n = \frac{n(n + 1)}{2}.$$

Lưu ý là số hình chữ nhật trong hình chữ nhật dòng kích thước $$n$$ cũng bằng số hình chữ nhật trong hình chữ nhật cột kích thước $$n$$. Do đó, công thức trong Quy tắc 1 cũng đúng cho *hình chữ nhật cột* kích thước $$n$$.

Dựa vào kết quả rút ra từ Quy tắc 1, ta tiếp tục với ví dụ sau về đếm số hình chữ nhật trong hình chữ nhật kích thước $$m \times n$$.

**Ví dụ 2.** *Trong hình dưới đây có bao nhiêu hình chữ nhật?*

![Hình 4 và phân tích theo từng dòng](/public/pi/tap4-so12/figures/fig07-hcn-ex2.svg)

**Lời giải.** Ta có Hình 4 là hình chữ nhật kích thước $$3 \times 4$$. Nhận thấy số hình chữ nhật trong Hình 4 bằng tổng số hình chữ nhật trong từng dòng, trong $$2$$ dòng ghép lại và $$3$$ dòng ghép lại. Bây giờ, ta tính số hình chữ nhật theo từng trường hợp trên.

*Nhóm 1.* Các hình chữ nhật trên từng dòng.

Theo Quy tắc 1, mỗi dòng của Hình 4 là một hình chữ nhật dòng kích thước $$4$$ nên có số hình chữ nhật là: $$1 + 2 + 3 + 4 = 10$$. Do đó, tổng số hình chữ nhật trên mỗi dòng là: $$3 \times 10 = 30$$.

*Nhóm 2.* Các hình chữ nhật theo $$2$$ dòng ghép lại.

Ta có hai trường hợp $$2$$ dòng ghép lại là: dòng $$1$$ và dòng $$2$$; dòng $$2$$ và dòng $$3$$. Ta có thể xem chúng như hai hình chữ nhật dòng mới. Theo trường hợp 1, mỗi kiểu này có $$1 + 2 + 3 + 4 = 10$$ hình chữ nhật nằm trên cả hai dòng. Vậy có $$2 \times 10 = 20$$ hình chữ nhật trong nhóm này.

*Nhóm 3.* Các hình chữ nhật trên $$3$$ dòng ghép lại.

Ta thấy chỉ có một trường hợp $$3$$ dòng (dòng $$1$$, dòng $$2$$ và dòng $$3$$) và số hình chữ nhật nằm trên cả ba dòng của nó bằng $$1 + 2 + 3 + 4 = 10$$. Như vậy, có $$10$$ hình chữ nhật trong trường hợp này.

![Phân tích Nhóm 2 và Nhóm 3](/public/pi/tap4-so12/figures/fig08-hcn-ex2-23.svg)

Từ những tính toán và lập luận ở trên, ta có

– Tổng số hình chữ nhật theo từng dòng là: $$3 \times (1 + 2 + 3 + 4)$$;

– Tổng số hình chữ nhật theo $$2$$ dòng ghép lại là: $$2 \times (1 + 2 + 3 + 4)$$;

– Tổng số hình chữ nhật theo $$3$$ dòng ghép lại là: $$1 \times (1 + 2 + 3 + 4)$$.

Do đó, tổng số hình chữ nhật trong hình chữ nhật kích thước $$3 \times 4$$ là:

$$(1 + 2 + 3) \times (1 + 2 + 3 + 4) = 60.$$

Từ kết quả trong Ví dụ 2, ta thấy số hình chữ nhật trong một hình chữ nhật kích thước $$3 \times 4$$ bằng tổng $$(1 + 2 + 3)$$ nhân với tổng $$(1 + 2 + 3 + 4)$$. Quả là đẹp phải không các bạn nhỏ? Hơn nữa, bằng cách làm hoàn toàn tương tự như trên, chúng ta cũng có thể chỉ ra công thức kiểu này đúng cho mọi hình chữ nhật kích thước $$m \times n$$ với $$m, n$$ bất kỳ. Điều này thật là tuyệt diệu để chúng ta rút “câu thần chú” sau.

> **Quy tắc 2.** *Số hình chữ nhật trong một hình chữ nhật kích thước $$m \times n$$ bằng*
>
> $$(1 + 2 + \dots + m) \times (1 + 2 + \dots + n) = \frac{m(m + 1)}{2} \times \frac{n(n + 1)}{2} = \frac{mn(m + 1)(n + 1)}{4}.$$

Hai “câu thần chú” vừa đưa ra trở thành những công cụ rất hữu hiệu để giúp ta làm được nhiều bài toán đếm hình chữ nhật. Chẳng hạn, chúng ta hãy xét ví dụ sau.

**Ví dụ 3.** *Hãy đếm số hình chữ nhật trong hình sau.*

![Hình 5 và Hình 5.4](/public/pi/tap4-so12/figures/fig09-hcn-ex3.svg)

**Lời giải.** Hình 5 không phải là một dạng hình chữ nhật kích thước $$m \times n$$, do đó chúng ta không thể áp dụng thẳng những quy tắc vừa tìm được ở trên. Tuy nhiên, ta thấy ngay Hình 5 được ghép bởi $$3$$ hình chữ nhật dòng (cột) kích thước $$4$$ sau:

- Hình 5.1 (dòng kích thước $$4$$ trên cùng): có $$1 + 2 + 3 + 4 = 10$$ hình chữ nhật;
- Hình 5.2 (cột kích thước $$4$$ ở giữa): có $$1 + 2 + 3 + 4 = 10$$ hình chữ nhật;
- Hình 5.3 (dòng kích thước $$4$$ dưới cùng): có $$1 + 2 + 3 + 4 = 10$$ hình chữ nhật.

Tổng cộng: $$10 + 10 + 10 = 30$$.

Theo Quy tắc 1, các Hình 5.1, Hình 5.2 và Hình 5.3 đều có $$1 + 2 + 3 + 4 = 10$$ hình chữ nhật. Tuy nhiên, ta thấy Hình 5.2 trùng với Hình 5.1 và Hình 5.3 tại $$2$$ ô hình chữ nhật đơn màu cam như minh họa trong Hình 5.4.

Do đó, số hình chữ nhật trong Hình 5 là:

$$10 + 10 + 10 - 1 - 1 = 28.$$

Chúng ta vừa hoàn thành xong nhiệm vụ thứ nhất về đếm hình chữ nhật, kỳ sau chúng ta sẽ tiếp tục với nhiệm vụ đếm hình vuông nhé!
