---
layout: pi_article
issue_slug: "tap3-so04"
volume: 3
issue: 4
year: 2019
slug: "ban-co-gioi-co-vua-khong"
section: "Góc Cờ"
title: "Bạn có giỏi Cờ vua không?"
author: "Hà Huy Minh"
pages: "63-64"
lang: vi
permalink: /pi/tap3-so04/ban-co-gioi-co-vua-khong/
---

*Tác giả: Hà Huy Minh (Auckland, New Zealand)*

---

Cờ vua là môn thể thao trí tuệ toàn cầu, nhưng việc xếp hạng trình độ người chơi chỉ bằng đối đầu trực tiếp thường gặp nghịch lý vòng tròn (chẳng hạn bộ ba đại kiện tướng Liên Xô cũ: Tigran Petrosian thường thắng Victor Korchnoi, Korchnoi thường thắng Mikhail Tal, còn Tal lại thường thắng Petrosian) hoặc thiếu dữ liệu khi hai kỳ thủ chưa từng gặp nhau.

## Hệ thống Elo rating của FIDE

Năm 1970, Liên đoàn Cờ vua Quốc tế (**FIDE**) chính thức áp dụng phương pháp xếp hạng thống kê của nhà toán học gốc Hungary **Arpad Elo** (1903–1992).

Mô hình Elo giả định phong độ của mỗi kỳ thủ tuân theo phân phối chuẩn với độ lệch chuẩn $$200$$ điểm và trung bình là chỉ số Elo hiện tại. Khi kỳ thủ $$A$$ (rating $$R_A$$) gặp kỳ thủ $$B$$ (rating $$R_B$$):

1. **Điểm kỳ vọng (expectation):**

$$E_A = \frac{1}{1 + 10^{(R_B - R_A)/400}}, \qquad E_B = \frac{1}{1 + 10^{(R_A - R_B)/400}},$$

với $$E_A + E_B = 1$$. Nếu chênh lệch $$400$$ điểm ($$R_A = R_B + 400$$), ta có $$E_A = \frac{1}{1 + 0{,}1} = \frac{10}{11}$$ và $$E_B = \frac{1}{1 + 10} = \frac{1}{11}$$ — người yếu hơn vẫn có cơ hội thắng!

2. **Cập nhật rating sau ván đấu:** Với kết quả thực tế $$S_A, S_B \in \{1; 0{,}5; 0\}$$ (thắng, hòa, thua; $$S_A + S_B = 1$$):

$$R'_A = R_A + K_A (S_A - E_A), \qquad R'_B = R_B + K_B (S_B - E_B).$$

3. **Hệ số phát triển $$K$$:** FIDE đặt $$K = 40$$ cho kỳ thủ dưới $$30$$ ván đấu chính thức hoặc dưới $$18$$ tuổi; sau đó giảm xuống $$K = 20$$, và giảm tiếp xuống $$K = 10$$ khi đạt rating $$2400$$ (tầm *International Master* / gần *Grandmaster*). Hệ số $$K$$ nhỏ đồng nghĩa với rating ổn định và đáng tin cậy.

Lời khuyên cho người yêu cờ là hãy đăng ký thi đấu các giải chính thức tính Elo (FIDE-rated tournaments), thi đấu từng đợt vừa phải rồi dành thời gian phân tích lại ván cờ để tích lũy kinh nghiệm.

---

## Thế cờ tàn cho kỳ sau

Trước khi tạm biệt, mời bạn xem thế cờ tàn nổi tiếng do **Richard Réti** sáng tác năm 1921 dưới đây và đánh giá xem quân Trắng phải đầu hàng (vì không đuổi kịp tốt thông đen) hay có thể **hòa** được? Kỳ sau chúng ta sẽ thảo luận khái niệm *khoảng cách và thời gian* trên bàn cờ qua ví dụ này.

![Thế cờ Richard Réti năm 1921](/public/pi/tap3-so04/figures/the-co-richard-reti-1921.svg)

*(Liên hệ tác giả và giao lưu cờ vua tại: http://bit.ly/playchesswithme)*
