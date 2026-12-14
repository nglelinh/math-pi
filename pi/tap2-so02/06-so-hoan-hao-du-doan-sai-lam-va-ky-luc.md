---
layout: pi_article
issue_slug: "tap2-so02"
volume: 2
issue: 2
year: 2018
slug: "so-hoan-hao-du-doan-sai-lam-va-ky-luc"
section: "Lịch sử Toán học"
title: "Số hoàn hảo - dự đoán, sai lầm và kỷ lục"
author: "Hà Huy Khoái"
pages: "42-45"
lang: vi
permalink: /pi/tap2-so02/so-hoan-hao-du-doan-sai-lam-va-ky-luc/
---

Ngày 4 tháng 1 năm 2018, cộng đồng toán học thế giới nhận tin vui: tìm ra số hoàn hảo thứ 50. Đó là số:

$$2^{77232916}(2^{77232917} - 1).$$

Đây là số lớn kỷ lục trong 50 số hoàn hảo được biết tại thời điểm đầu năm 2018, gồm khoảng $$46{,}5$$ triệu chữ số! Nếu viết lần lượt các chữ số của số đó với cỡ chữ $$10\text{ pt}$$, bạn sẽ cần một băng giấy dài khoảng $$120\text{ km}$$, tức là dài hơn khoảng cách từ Hồ Hoàn Kiếm đến Ninh Bình!

## 1. Pythagoras và dự đoán thiên tài: thế giới số

Cách đây hơn 2500 năm, Pythagoras và những nhà toán học Hy Lạp cổ đại say mê những con số có tính chất đẹp và kỳ lạ như $$6, 28, 496, 8128$$:

$$6 = 1 + 2 + 3;$$

$$28 = 1 + 2 + 4 + 7 + 14;$$

$$496 = 1 + 2 + 4 + 8 + 16 + 31 + 62 + 124 + 248;$$

$$8128 = 1 + 2 + 4 + 8 + 16 + 32 + 64 + 127 + 254 + 508 + 1016 + 2032 + 4064.$$

Mỗi số trên đây đều bằng tổng các *ước thực sự* (các ước nhỏ hơn chính nó).

**Định nghĩa.** Số nguyên dương $$n$$ được gọi là **hoàn hảo** nếu $$n$$ bằng tổng các ước thực sự của nó. (Nếu tổng ước thực sự lớn hơn $$n$$ gọi là số *thừa*, nhỏ hơn $$n$$ gọi là số *thiếu*).

Phát hiện về số hoàn hảo được ghi lại lần đầu tiên trong sách *Cơ sở* của Euclid (khoảng 300 TCN). Mệnh đề 36, quyển IX phát biểu theo ngôn ngữ hiện đại:

**Mệnh đề (Euclid).** Nếu $$n$$ là số nguyên lớn hơn $$1$$ sao cho $$2^n - 1$$ là một số nguyên tố thì $$2^{n-1}(2^n - 1)$$ là một số hoàn hảo.

Những số dạng này được gọi là *số Euclid*. Câu hỏi quan trọng nhất là: liệu có những số hoàn hảo nào khác với số Euclid hay không?

## 2. Dự đoán và sai lầm

Năm 100, Nicomachus viết cuốn *Introduction Arithmetica*, đưa ra 5 "khẳng định" không chứng minh:
1. Số hoàn hảo thứ $$n$$ có $$n$$ chữ số.
2. Mọi số hoàn hảo đều chẵn.
3. Chữ số tận cùng của các số hoàn hảo là $$6$$ và $$8$$ luân phiên nhau.
4. Mọi số hoàn hảo đều có dạng $$2^{n-1}(2^n - 1)$$, trong đó $$n > 1$$ và $$2^n - 1$$ là số nguyên tố.
5. Có vô hạn số hoàn hảo.

Năm 1509, nhà thần học và triết học Pháp Carlous Bovillus sai lầm khi cho rằng $$2^n - 1$$ là nguyên tố với mọi $$n$$ lẻ. Đến năm 1536, Hudalrichus Regius tạo bước đột phá khi phân tích được $$2^{11} - 1 = 2047 = 23 \cdot 89$$ (bác bỏ khẳng định của Bovillus), đồng thời chứng minh $$2^{13} - 1$$ nguyên tố và tìm ra số hoàn hảo thứ 5 là $$2^{12}(2^{13} - 1) = 33\,550\,336$$ (có 8 chữ số, bác bỏ khẳng định 1 của Nicomachus).

Năm 1638, René Descartes tin rằng không có số hoàn hảo chẵn nào ngoài số Euclid, còn Pierre de Fermat viết hai dãy số $$n$$ và $$2^n - 1$$ và phát hiện ra ba tính chất quan trọng, trong đó có: *mọi ước nguyên tố $$q$$ của $$2^p - 1$$ ($$p$$ nguyên tố lẻ) đều có dạng $$q = 2kp + 1$$*.

Hơn 2000 năm sau Euclid, **Leonhard Euler** (1707–1783) mới chứng minh trọn vẹn bài toán về số hoàn hảo chẵn:

**Định lý (Euclid–Euler).** Số chẵn $$n$$ là số hoàn hảo khi và chỉ khi $$n$$ có dạng:

$$n = 2^{p-1}(2^p - 1),$$

trong đó $$p$$ là số nguyên tố sao cho $$2^p - 1$$ cũng là số nguyên tố.

## 3. Đi tìm số hoàn hảo

Số $$M_p = 2^p - 1$$ gọi là **số Mersenne**; nếu là số nguyên tố thì gọi là **số nguyên tố Mersenne**. Tính chất $$q = 2kp + 1$$ của Fermat giúp rút ngắn đáng kể việc kiểm tra số nguyên tố Mersenne (chẳng hạn với $$M_{13} = 8191$$, chỉ cần thử chia cho $$53$$ và $$79$$ thay vì $$24$$ số nguyên tố nhỏ hơn $$\sqrt{8191}$$).

Con đường tìm kiếm số hoàn hảo có nhiều câu chuyện thú vị:
- Năm 1903, tại hội nghị Hội Toán học Mỹ, Frank Cole lên bảng phân tích:

$$2^{67} - 1 = 147\,573\,952\,589\,676\,412\,927 = 193\,707\,721 \times 761\,838\,257\,287$$

sau 3 năm tận dụng mọi ngày chủ nhật để tính tay!
- Khi số nguyên tố Mersenne thứ 23 ($$M_{11213}$$) được tìm thấy tại Đại học Illinois, người ta phát hành con tem mang dòng chữ "$$2^{11213} - 1$$ là số nguyên tố".
- Số nguyên tố Mersenne thứ 25 và 26 được hai học sinh phổ thông L. Nickel và C. Noll tìm ra nhờ máy tính lớn của trường.
- Cho đến nay, $$2^{88}(2^{89} - 1)$$ là số hoàn hảo lớn nhất được tìm thấy bằng tính toán thủ công.
- Ngày nay, dự án mạng phân tán **GIMPS** (*Great Internet Mersenne Prime Search*) thu hút hàng chục ngàn người tham gia và đã công bố số hoàn hảo thứ 50 vào ngày 4/1/2018.

Hai khẳng định của Nicomachus đến nay vẫn là hai giả thuyết lớn chưa có lời giải của Toán học:
- **Giả thuyết 1.** Không tồn tại số hoàn hảo lẻ.
- **Giả thuyết 2.** Tồn tại vô hạn số hoàn hảo.
