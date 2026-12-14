---
layout: pi_article
issue_slug: "tap1-so11"
volume: 1
issue: 11
year: 2017
slug: "07-bai-6-de-thi-imo-1982"
section: "Đấu trường Toán học"
title: "Bài 6 Đề thi IMO 1982"
author: "Lê Tự Quốc Thắng, Trần Tuấn Hiệp"
pages: "39–40"
lang: vi
permalink: /pi/tap1-so11/07-bai-6-de-thi-imo-1982/
---

Trong lịch sử IMO, tính đến năm 2017 có ba bài toán do Việt Nam đề xuất được chọn vào đề thi chính thức: bài của cố PGS. Phan Đức Chính (IMO 1977), bài của cố PGS. **Văn Như Cương** (IMO 1982), và bài của TS. Nguyễn Minh Đức (IMO 1987). Bài viết này giới thiệu lại Bài số 6 (bài khó nhất) của IMO 1982 cùng lời bình và phiên bản mở rộng 3 chiều tưởng nhớ Thầy Văn Như Cương.

## Phát biểu bài toán (IMO 1982, Bài 6)

> Cho $$S$$ là một hình vuông có cạnh bằng $$100$$ và $$L$$ là một đường gấp khúc không tự cắt, tạo thành từ các đoạn thẳng $$A_0 A_1, A_1 A_2, \dots, A_{n-1} A_n$$ với $$A_0 \neq A_n$$. Giả sử rằng với mỗi một điểm $$P$$ trên biên của $$S$$, đều tồn tại một điểm thuộc $$L$$ cách $$P$$ không quá $$\frac{1}{2}$$. Chứng minh rằng tồn tại hai điểm $$X$$ và $$Y$$ thuộc $$L$$ sao cho khoảng cách giữa $$X$$ và $$Y$$ không vượt quá $$1$$ và độ dài của phần đường gấp khúc $$L$$ nằm giữa $$X$$ và $$Y$$ không nhỏ hơn $$198$$.

*(Thầy Văn Như Cương từng ví von vui trên truyền hình: một ngôi làng hình vuông cạnh $$100\,\text{km}$$ có một con sông chảy ngang qua; bất cứ điểm nào trên chu vi làng cũng cách sông không quá $$0{,}5\,\text{km}$$ thì có 2 điểm trên sông cách nhau không quá $$1\,\text{km}$$ theo đường chim bay nhưng cách nhau ít nhất $$198\,\text{km}$$ dọc theo dòng sông.)*

Tại IMO 1982 chỉ có **20 thí sinh** giải được bài này, trong đó có **Lê Tự Quốc Thắng** — một trong 3 thí sinh đạt điểm tuyệt đối $$42/42$$ (cùng Bruno Haible và Grigorij Perelman). Đây cũng là lần đầu tiên một bài toán IMO sử dụng tư tưởng **tôpô sơ đẳng** (nếu đoạn thẳng $$[0, 1]$$ là hợp của hai tập đóng không rỗng thì chúng phải có điểm chung).

## Lời giải

![Phủ sóng đường gấp khúc L trong hình vuông cạnh 100](/public/pi/tap1-so11/figures/imo-1982-p6-square.svg)

Gọi hình vuông là $$ABCD$$. Theo giả thiết, trên $$L$$ tồn tại bốn điểm $$A', B', C', D'$$ sao cho khoảng cách $$AA', BB', CC', DD'$$ đều $$\le \frac{1}{2}$$. Không mất tổng quát, giả sử $$A'$$ gần $$A_0$$ nhất theo đường đi trên $$L$$, và trong hai điểm $$B', D'$$ thì $$D'$$ gần $$A_0$$ hơn (tức $$L$$ đi qua $$A'$$ rồi $$D'$$ rồi $$B'$$).

Xét **phần phủ sóng** bán kính $$\frac{1}{2}$$ xung quanh các điểm trên $$L$$:
- Phần phủ sóng của đoạn $$L$$ từ $$A_0$$ đến $$D'$$ là một tập đóng cắt cạnh $$AB$$ (chứa ít nhất điểm $$A$$). Gọi $$T$$ là điểm trên $$AB$$ xa $$A$$ nhất thuộc phần phủ sóng này.
- Đoạn $$TB$$ nằm ngoài phần phủ sóng của đoạn $$A_0 D'$$ (trừ điểm $$T$$), nên toàn bộ đoạn mở $$(T, B]$$ phải được phủ bởi phần còn lại của $$L$$ từ $$D'$$ đến $$A_n$$. Vì phần phủ sóng của đoạn $$D' A_n$$ cũng là tập đóng nên nó chứa cả đầu mút $$T$$.

Do đó điểm $$T \in AB$$ đồng thời thuộc phần phủ sóng của cả hai phần đường gấp khúc: tồn tại $$X$$ thuộc đoạn $$A_0 D'$$ và $$Y$$ thuộc đoạn $$D' A_n$$ sao cho $$TX \le \frac{1}{2}$$ và $$TY \le \frac{1}{2}$$. Theo bất đẳng thức tam giác:
$$XY \le TX + TY \le 1.$$
Mặt khác, vì $$T$$ nằm trên $$AB$$, $$X, Y$$ cách $$T$$ không quá $$\frac{1}{2}$$ và $$DD' \le \frac{1}{2}$$, nên:
$$XD' \ge TD - \frac{1}{2} - \frac{1}{2} \ge 100 - 1 = 99, \qquad YD' \ge TD - \frac{1}{2} - \frac{1}{2} \ge 99.$$
Suy ra phần đường gấp khúc $$L$$ nối $$X$$ qua $$D'$$ tới $$Y$$ có độ dài tối thiểu là $$99 + 99 = 198$$.

## Phiên bản 3 chiều (tưởng nhớ Thầy Văn Như Cương)

> Cho một hộp vuông $$S$$ có cạnh $$100$$ và đường gấp khúc không tự cắt $$L$$ chạy trong hộp vuông đó. Nếu mọi điểm $$P \in S$$ đều cách $$L$$ không quá $$\frac{1}{2}$$ thì tồn tại hai điểm $$X, Y \in L$$ sao cho $$XY \le 1$$ và phần của $$L$$ nằm giữa $$X$$ và $$Y$$ lớn hơn $$242$$.
