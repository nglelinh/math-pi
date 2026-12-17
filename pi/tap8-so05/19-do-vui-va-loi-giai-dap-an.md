---
layout: pi_article
issue_slug: "tap8-so05"
section: "Đố vui & Đáp án"
title: "Đố vui & Lời giải, đáp án"
author: "Hoàng Đức Dũng (st)"
pages: "60 & Bìa 4"
lang: vi
permalink: /pi/tap8-so05/do-vui-va-loi-giai-dap-an/
---

## Đố vui (Bìa 4)

Trên Đảo Kỳ Nhông có $$3000$$ con kỳ nhông thuộc ba màu: $$900$$ con màu xanh, $$1000$$ con màu đỏ và $$1100$$ con màu vàng. Mỗi khi hai con kỳ nhông khác màu gặp nhau, cả hai con lập tức đồng thời đổi sang màu thứ ba (ví dụ, một con xanh gặp một con đỏ thì cả hai cùng biến thành màu vàng).

**Câu hỏi:** Hỏi có khi nào tất cả $$3000$$ con kỳ nhông trên đảo đều có cùng một màu hay không?

---

## Lời giải, đáp án (tr. 60)

### 1. Lời giải bài *Ai là fan của đội nào?* (tr. 14)

**Đáp án:** **Không thể.**

Giả sử trong số các fan của đội FC Dừa và trong số các fan của đội FC Chuối đều có số thổ dân nói dối bằng nhau và bằng $$k$$ người.

Khi đó, có tổng cộng $$2k$$ thổ dân đến từ bộ tộc Lừa Dối. Vì vậy, câu *"Ngồi bên phải cạnh tôi là một fan của đội FC Dừa"* bị nói dối đúng $$2k$$ lần (một số chẵn lần).

Suy ra trong số $$50$$ thổ dân ngồi quanh bàn tròn, phải có một số chẵn người có người ngồi bên cạnh phía tay phải là fan của đội FC Chuối. Tuy nhiên, điều này không thể xảy ra, vì có tổng cộng $$25$$ fan của đội FC Chuối; mỗi fan này tương ứng duy nhất với một người ngồi ngay bên trái anh ta, do đó số người có người ngồi bên phải là fan của FC Chuối đúng bằng $$25$$ — là một số lẻ! Mâu thuẫn.

Vậy trong số các fan của FC Dừa và trong số các fan của FC Chuối, số thổ dân thuộc bộ tộc Lừa Dối không thể bằng nhau.

### 2. Lời giải bài *Đố vui* (Đảo Kỳ Nhông)

**Đáp án:** **Không bao giờ.**

Gọi $$a, b, c$$ lần lượt là số kỳ nhông màu xanh, đỏ, vàng tại một thời điểm, và $$a', b', c'$$ là số kỳ nhông tương ứng ngay sau khi hai con khác màu gặp nhau. Xét cả ba khả năng:
- Nếu $$1$$ con xanh và $$1$$ con đỏ gặp nhau: $$a' = a - 1$$, $$b' = b - 1$$, $$c' = c + 2 \implies a' - b' = a - b$$.
- Nếu $$1$$ con đỏ và $$1$$ con vàng gặp nhau: $$a' = a + 2$$, $$b' = b - 1$$, $$c' = c - 1 \implies a' - b' = a - b + 3$$.
- Nếu $$1$$ con vàng và $$1$$ con xanh gặp nhau: $$a' = a - 1$$, $$b' = b + 2$$, $$c' = c - 1 \implies a' - b' = a - b - 3$$.

Trong mọi trường hợp, $$a' - b' \equiv a - b \pmod 3$$. Như vậy, số dư khi chia cho $$3$$ của hiệu số giữa số kỳ nhông màu xanh và số kỳ nhông màu đỏ là một **bất biến**.

Ban đầu, hiệu số này là $$a - b = 900 - 1000 = -100$$, không chia hết cho $$3$$. Do đó tại mọi thời điểm, hiệu số giữa số kỳ nhông xanh và đỏ không bao giờ chia hết cho $$3$$.

Mặt khác, nếu cả $$3000$$ con kỳ nhông cùng một màu thì hiệu số $$a - b$$ chỉ có thể bằng $$0$$ (nếu tất cả màu vàng), $$3000$$ (nếu tất cả màu xanh) hoặc $$-3000$$ (nếu tất cả màu đỏ) — cả ba giá trị này đều chia hết cho $$3$$. Mâu thuẫn!

Vậy không bao giờ cả $$3000$$ con kỳ nhông trên đảo có cùng một màu.
