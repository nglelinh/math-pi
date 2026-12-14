---
layout: pi_article
issue_slug: "tap2-so11"
volume: 2
issue: 11
year: 2018
slug: "07-natural-deduction"
section: "Đường vào Toán học"
title: "An introduction to Natural Deduction"
author: "Bruno Dinis"
pages: "47–50"
lang: vi
permalink: /pi/tap2-so11/07-natural-deduction/
---

**Suy diễn tự nhiên** (*Natural Deduction*), do Gerhard Gentzen đề xuất năm 1934 và Dag Prawitz phát triển chi tiết, là một hệ thống chứng minh trong Logic toán học phản ánh rất gần với cách suy luận thực tế của các nhà toán học (như chứng minh chia trường hợp hay chứng minh phản chứng *reductio ad absurdum*).

## Ngôn ngữ logic mệnh đề

Ngôn ngữ của hệ thống gồm:
1. Dấu ngoặc `(`, `)`.
2. Các phép nối logic: hội ($$\land$$), tuyển ($$\lor$$), kéo theo ($$\to$$) và hằng sai $$\bot$$ (*absurdum* / *bottom*).
3. Các biến mệnh đề nguyên tử: $$p_1, p_2, p_3, \dots$$

## Cây suy diễn và các quy tắc cơ bản

Trong suy diễn tự nhiên dạng cây (tree-style derivations), mỗi phép nối logic có hai loại quy tắc: **quy tắc nhập** (*Introduction*, ký hiệu $$I$$) và **quy tắc khử** (*Elimination*, ký hiệu $$E$$):

![Cây suy diễn tự nhiên](/public/pi/tap2-so11/figures/natural-deduction-tree.svg)

- **Phép hội ($$\land$$):** Từ $$A$$ và $$B$$ suy ra $$A \land B$$ ($$\land I$$); từ $$A \land B$$ suy ra $$A$$ hoặc $$B$$ ($$\land E$$).
- **Phép kéo theo ($$\to$$):** Nếu giả sử $$A$$ suy ra được $$B$$ thì khử giả thiết $$[A]$$ để kết luận $$A \to B$$ ($$\to I$$); từ $$A \to B$$ và $$A$$ suy ra $$B$$ (*Modus Ponens*, $$\to E$$).
- **Phép tuyển ($$\lor$$) và Phản chứng ($$\neg E$$):** Quy tắc $$\lor E$$ tương ứng với chứng minh chia trường hợp, còn quy tắc khử phủ định / $$\bot$$ tương ứng với phép chứng minh phản chứng.
