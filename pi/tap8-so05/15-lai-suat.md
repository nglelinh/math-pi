---
layout: pi_article
issue_slug: "tap8-so05"
section: "Vui cùng Pi"
title: "Lãi suất"
author: "DGFM"
pages: "61"
lang: vi
permalink: /pi/tap8-so05/lai-suat/
---

*(Theo **2023 Comic Challenge** — Hiệp hội Toán học Tài chính và Bảo hiểm Đức — DGVFM, Cologne, Đức)*

Lãi suất đóng một vai trò quan trọng trong bảo hiểm và tài chính. Về mặt toán học, lãi suất trở nên đặc biệt thú vị khi nó được tính gộp theo những khoảng thời gian ngày càng nhỏ (lãi kép liên tục).

Xét $$1$$ euro gửi với lãi suất $$100\%$$ mỗi năm:
- Nếu tính lãi $$1$$ lần/năm ($$1 \times 100\%$$): sau $$1$$ năm ta có $$(1 + 1)^1 = 2$$ euro.
- Nếu tính lãi $$4$$ lần/năm ($$4 \times 25\%$$): sau $$1$$ năm ta có $$\left(1 + \frac{1}{4}\right)^4 \approx 2{,}4414$$ euro.
- Nếu tính lãi $$12$$ lần/năm ($$12 \times 8{,}33\%$$): sau $$1$$ năm ta có $$\left(1 + \frac{1}{12}\right)^{12} \approx 2{,}6130$$ euro.
- Khi số kỳ ghép lãi $$n \to \infty$$ (tính lãi trên vô hạn những khoảng thời gian vô cùng nhỏ), giá trị của $$1$$ euro sau một năm tiến tới hằng số Euler $$e$$:

$$\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2{,}71828\dots$$

Bài toán này bắt nguồn từ nhà toán học Thụy Sĩ **Jakob Bernoulli**, người đã phát hiện và giải quyết vấn đề lãi kép liên tục ngay từ thế kỷ 17 — một minh họa sống động cho tính phổ quát của toán học.
