---
layout: pi_article
issue_slug: "tap2-so08"
volume: 2
issue: 8
year: 2018
slug: "toan-hoc-va-bao-hiem"
section: "Toán học và Đời sống"
title: "Toán học và bảo hiểm"
author: "Nguyễn Hoàng Vũ"
pages: "5-9"
lang: vi
permalink: /pi/tap2-so08/toan-hoc-va-bao-hiem/
---

Để đảm bảo tài chính cho tương lai, người dân thường tham gia hai hoạt động phổ biến: *Gửi tiết kiệm ngân hàng* và *Bảo hiểm*. Với loại hình bảo hiểm chi trả trọn đời thuở sơ khai (mua một lần, nhận khoản tiền cố định hàng năm cho đến khi qua đời), các nhà nước thế kỷ 17 bắt đầu bán bảo hiểm để gây quỹ. Để kinh doanh có lãi, công ty bảo hiểm phải tính toán dựa trên hai yếu tố: **lãi suất gộp** và **tuổi thọ của người mua**.

## Johan de Witt và mô hình lý thuyết đầu tiên

Johan de Witt (1625–1672), Thủ tướng Hà Lan đồng thời là nhà toán học đặt nền móng cho hình học tọa độ đường conic, đã giải bài toán định giá bảo hiểm trọn đời dựa trên một nhóm giả định gồm 768 người chết dần theo quy luật:
- 6 người chết mỗi 6 tháng trong 50 năm đầu tiên,
- 4 người chết mỗi 6 tháng trong 10 năm tiếp theo,
- 3 người chết mỗi 6 tháng trong 10 năm tiếp theo nữa,
- 2 người chết mỗi 6 tháng trong 7 năm tiếp.

Giả sử lãi suất ngân hàng là $$2\%$$ cho kỳ hạn 6 tháng (lãi nhập gốc) và mỗi 6 tháng công ty trả cho người mua khoản cố định $$A$$. Số tiền $$X$$ công ty cần gửi ban đầu để đủ trả cho một người sống $$n/2$$ năm ($$n$$ chẵn) là:

$$X = x_1 + x_2 + \cdots + x_n = A\cdot\left(1{,}02^{-1} + 1{,}02^{-2} + \cdots + 1{,}02^{-n}\right) = 50A\left(1 - 1{,}02^{-n}\right).$$

Từ đó, de Witt khuyến cáo lấy trung bình cộng của 768 giá trị $$X$$ làm căn cứ định giá gói bảo hiểm.

## Johan Hudde và dữ liệu thống kê thực tế

Cùng thời với de Witt, Thị trưởng Amsterdam **Johan Hudde** (1628–1704) sử dụng dữ liệu thực tế từ 1.495 người mua bảo hiểm tại Amsterdam (1586–1590). Với lãi suất $$4\%/\text{năm}$$, Hudde tính được giá gói bảo hiểm trọn đời cho trẻ 6 tuổi là $$17{,}2 \cdot A$$. Từ công thức tổng quát:

$$\frac{A}{r}\left(1 - (1 + r)^{-n}\right) = 17{,}2 A \quad (r = 0{,}04)$$

ta suy ra $$n \approx 29{,}7$$ năm, nghĩa là một đứa trẻ 6 tuổi ở châu Âu thế kỷ 17 có kỳ vọng sống trung bình đến khoảng 35,7 tuổi.

## Edmond Halley và bảng thống kê dân số

Năm 1693, **Edmond Halley** (1656–1742) phân tích dữ liệu độ tuổi cư dân thành phố Breslau (Đức) đến 84 tuổi. Dữ liệu 8 tuổi đầu cho thấy tỷ lệ tử vong trẻ sơ sinh rất cao:

| Tuổi | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Số người | 1000 | 855 | 798 | 760 | 732 | 710 | 692 | 680 |

Với trẻ 5 tuổi mua bảo hiểm trọn đời trả $$A$$ mỗi năm ở lãi suất $$4\%/\text{năm}$$, giá trị hiện tại của các khoản chi trả nhân thêm xác suất sống sót là:

- Năm 1: $$A \cdot 1{,}04^{-1} \cdot \frac{710}{732} = 0{,}9326 \cdot A$$
- Năm 2: $$A \cdot 1{,}04^{-2} \cdot \frac{692}{732} = 0{,}8740 \cdot A$$
- Năm 3: $$A \cdot 1{,}04^{-3} \cdot \frac{680}{732} = 0{,}8258 \cdot A$$

Cộng toàn bộ các năm cho đến hết bảng sẽ cho ra giá gói bảo hiểm.

## Abraham de Moivre và công thức xấp xỉ

Để giảm khối lượng tính toán cuối thế kỷ 17, nhà toán học Pháp lưu vong **Abraham de Moivre** (1667–1754) giả định số người sống giảm theo cấp số cộng: từ $$N$$ người ban đầu, mỗi năm có $$d$$ người chết, nên sau $$n$$ năm còn $$N - nd$$ người (xác suất sống là $$(N - nd)/N$$). Khi $$N/d$$ nguyên, giá gói bảo hiểm là:

$$A(1+r)^{-1}\frac{N-d}{N} + A(1+r)^{-2}\frac{N-2d}{N} + \cdots + A(1+r)^{-N/d}\cdot 0.$$

Bài toán quy về tính tổng đại số:

$$S = 1 + 2x + 3x^2 + \cdots + nx^{n-1} = \frac{1 - x^n}{(1 - x)^2} - \frac{nx^n}{1 - x}.$$

Phép xấp xỉ của de Moivre đủ chính xác để áp dụng trong thực tế thời bấy giờ. Những bước tiến này vào nửa đầu thế kỷ 18 đã đặt nền móng cho ngành **khoa học bảo hiểm** (*actuarial science*) kết hợp toán học, thống kê và tài chính hiện đại.
