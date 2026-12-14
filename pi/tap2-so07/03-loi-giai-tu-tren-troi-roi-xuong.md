---
layout: pi_article
issue_slug: "tap2-so07"
volume: 2
issue: 7
year: 2018
slug: "03-loi-giai-tu-tren-troi-roi-xuong"
section: "Giải toán cùng bạn"
title: "Lời giải từ trên trời rơi xuống? (tiếp theo và hết)"
author: "Lê Huy"
pages: "12–16"
lang: vi
permalink: /pi/tap2-so07/03-loi-giai-tu-tren-troi-roi-xuong/
---

Tiếp nối phần 1 (*Tạp chí Pi* Tập 2, số tháng 6/2018), bài viết phân tích quá trình khái quát hóa từ phương trình hàm Olympic Romania 1978:

$$f(f(n)) = n^2 \qquad \forall n \in \mathbb{N}^*$$

sang lớp phương trình hàm tổng quát hơn:

$$f(f(n)) = g(n) \qquad \forall n \in \mathbb{N}^*.$$

## Hai luận cứ then chốt của phương pháp giải

Trong lời giải bài toán $$f(f(n)) = n^2$$, hai tính chất quyết định của tập số chính phương $$\mathrm{CP}$$ và phần bù $$\overline{\mathrm{CP}} = \mathbb{N}^* \setminus \mathrm{CP}$$ là:

1. **Luận cứ 1 (Phân hoạch quỹ đạo):** Mọi số $$m \in \mathrm{CP}$$ đều biểu diễn duy nhất dưới dạng $$m = q^{2^k}$$ với $$q \in \overline{\mathrm{CP}}$$ và $$k \in \mathbb{N}^*$$.
2. **Luận cứ 2 (Ghép cặp trên tập không chính phương):** Với mỗi $$u \in \overline{\mathrm{CP}}$$, tồn tại duy nhất $$v \in \overline{\mathrm{CP}}$$ sao cho hoặc $$f(u) = v, f(v) = u^2$$, hoặc $$f(u) = v^2, f(v) = u$$.

## Tổng quát hóa cho hàm $$g : \mathbb{N}^* \to \mathbb{N}^*$$

Ký hiệu $$G = \{g(n) \mid n \in \mathbb{N}^*\}$$ và $$\overline{G} = \mathbb{N}^* \setminus G$$. Để giải phương trình $$f(f(n)) = g(n)$$ bằng đúng tinh thần trên, hàm $$g$$ chỉ cần thỏa mãn hai điều kiện tự nhiên:

- $$g$$ là một **đơn ánh** trên $$\mathbb{N}^*$$ (nhờ đó mỗi phần tử trong $$G$$ có duy nhất một tiền ảnh qua $$g$$).
- Mọi quỹ đạo lặp $$m, g^{-1}(m), g^{-2}(m), \dots$$ đều dừng lại sau hữu hạn bước tại một phần tử duy nhất thuộc $$\overline{G}$$, tức là với mọi $$m \in G$$, tồn tại duy nhất $$q \in \overline{G}$$ và $$k \in \mathbb{N}^*$$ sao cho $$m = g^{[k]}(q)$$.

Khi đó, mọi nghiệm $$f$$ được xác định hoàn toàn thông qua một phép phân hoạch tập $$\overline{G}$$ thành các cặp (hoặc chu trình độ dài chẵn) $${u, v}$$ với $$f(u) = v, f(v) = g(u)$$, rồi lan truyền duy nhất lên toàn bộ $$G$$ bằng công thức $$f(g(n)) = g(f(n))$$.
