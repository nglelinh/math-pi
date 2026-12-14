---
layout: pi_article
issue_slug: "tap2-so04"
volume: 2
issue: 4
year: 2018
slug: "giai-dap-bai-lau-dai-cua-nha-vua"
section: "Quán Toán"
title: "Giải đáp bài Lâu đài của Nhà vua"
author: "Phan Thanh Hồng - Nguyễn Thị Nhung"
pages: "38"
lang: vi
permalink: /pi/tap2-so04/giai-dap-bai-lau-dai-cua-nha-vua/
---

*(Xem Tạp chí Pi, Tập 1, Số 6.2017)*

Chúng ta cùng giúp người kiến trúc sư một tay nhé. Coi 10 lâu đài là những điểm $$A_1, A_2, \dots, A_{10}$$ và 5 bức tường thành là những đoạn thẳng mà trên mỗi đoạn có đúng 4 điểm trong 10 điểm nói trên.

Giả sử có thể thiết kế được sơ đồ như ý nhà vua thì sẽ có ít nhất một điểm nằm ở miền trong của một đa giác $$P$$ tạo ra được từ những đoạn thẳng. Trên hai cạnh của đa giác đó ta đã có 7 điểm, ta gọi 3 điểm ở 3 đỉnh là $$A_1, A_2, A_3$$ như Hình 1:

![Hình 1](/public/pi/tap2-so04/figures/lau-dai-h1.svg)

Nếu có 3 điểm ở trong miền trong của $$P$$ thì những cạnh còn lại của đa giác cần đi qua một số điểm nào đó trong 7 điểm nói trên. Tuy nhiên, trừ $$A_1 A_2, A_1 A_3$$ từ 7 điểm này các đoạn thẳng có thể tạo ra được chỉ còn chứa đúng 2 điểm. Điều này vi phạm yêu cầu trên mỗi bức tường có đúng 4 lâu đài. Do vậy số lâu đài được bảo vệ nghiêm ngặt không thể vượt quá 2.

Vậy có thể thiết kế được sơ đồ mà bảo vệ được 2 lâu đài hay không? Giả sử là có thì cạnh còn lại của đa giác có thể chứa 2 điểm này không thể là $$A_2 A_3$$ vì trên đó phải có thêm 2 điểm nữa và như thế trên các cạnh của đa giác đã có 9 điểm rồi! Vậy sơ đồ trên cần được bổ sung 2 đoạn thẳng $$a, b$$ như Hình 2:

![Hình 2](/public/pi/tap2-so04/figures/lau-dai-h2.svg)

Trên mỗi đoạn $$a$$ và $$b$$ cần có 2 điểm nữa để thỏa mãn điều kiện có 4 điểm (lâu đài) trên mỗi đoạn thẳng (bức tường), mà ta chỉ còn 3 điểm thôi, nên giao điểm của $$a$$ và $$b$$ phải là một lâu đài mà ta gọi là $$A_8$$ (xem Hình 3):

![Hình 3](/public/pi/tap2-so04/figures/lau-dai-h3.svg)

Ta đã có 4 đường thẳng trên mỗi đường đều có 3 điểm. Bây giờ đặt lên mỗi đoạn $$a, b$$ một điểm nằm ở phần trong của tứ giác $$A_1 A_2 A_8 A_3$$ và tạo ra đoạn thẳng cuối cùng. Từ đó người kiến trúc sư có thể vẽ sơ đồ đáp ứng tối đa yêu cầu của nhà vua, với 2 lâu đài $$A_9, A_{10}$$ được bảo vệ nghiêm ngặt, như Hình 4 dưới đây:

![Hình 4](/public/pi/tap2-so04/figures/lau-dai-h4.svg)
