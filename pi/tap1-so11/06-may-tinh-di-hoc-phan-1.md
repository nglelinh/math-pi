---
layout: pi_article
issue_slug: "tap1-so11"
volume: 1
issue: 11
year: 2017
slug: "06-may-tinh-di-hoc-phan-1"
section: "Toán học và Công nghệ"
title: "Máy tính đi học: Giới thiệu lý thuyết học máy (phần 1)"
author: "Nguyễn Hùng Sơn"
pages: "35–38"
lang: vi
permalink: /pi/tap1-so11/06-may-tinh-di-hoc-phan-1/
---

Bài toán **phân lớp** (*classification*) và **nhận biết khái niệm** (*concept learning*) là một trong những trụ cột của Học máy (*Machine Learning*). Khác với quy nạp toán học hoàn toàn, học máy thực hiện **suy luận quy nạp không hoàn toàn**: từ một tập hữu hạn các ví dụ mẫu, máy tính rút ra một giả thuyết tổng quát có độ chính xác cao.

## Độ sai lệch của giả thuyết

Cho không gian đối tượng $$\mathcal{X}$$ phân phối theo xác suất $$D$$, tập các khái niệm $$\mathcal{C}$$ và tập các giả thuyết $$\mathcal{H}$$. Với mỗi khái niệm $$c \in \mathcal{C}$$ và giả thuyết $$h \in \mathcal{H}$$, độ sai lệch (*error*) của $$h$$ so với $$c$$ là:
$$\operatorname{error}_D(h) = P_D(h \neq c) = P_D(\{x \in \mathcal{X} : h(x) \neq c(x)\}).$$
Khi $$\mathcal{X}$$ quá lớn hoặc vô hạn, ta ước lượng độ sai lệch bằng tập kiểm thử $$T$$:
$$\operatorname{error}_T(h) = \frac{\lvert \{x \in T : h(x) \neq c(x)\} \rvert}{\lvert T \rvert}.$$

## Học có lẽ gần như chính xác (PAC Learning)

Gọi $$\mathcal{S}(m, c)$$ là tập các mẫu huấn luyện gồm $$m$$ phần tử $$S = \{(x_1, c(x_1)), \dots, (x_m, c(x_m))\}$$.

**Định nghĩa 1 (PAC Learning):** Tập khái niệm $$\mathcal{C}$$ *có khả năng học được một cách có lẽ gần như chính xác* nhờ tập giả thuyết $$\mathcal{H}$$ bởi thuật toán $$\mathcal{L}$$ nếu với mọi $$0 < \varepsilon, \delta < 1$$, tồn tại $$m_0 = m_0(\varepsilon, \delta)$$ (là đa thức theo $$\frac{1}{\varepsilon}, \frac{1}{\delta}$$) sao cho với mọi $$c \in \mathcal{C}$$, mọi phân phối $$D$$ và mọi $$m > m_0$$:
$$P\bigl(\{S \in \mathcal{S}(m, c) : \operatorname{error}_c(\mathcal{L}(S)) < \varepsilon\}\bigr) > 1 - \delta.$$

### Ví dụ minh họa trên không gian Bool $$\mathcal{X} = \{0, 1\}^3$$
Xét tập các hàm đơn thức Bool trên 3 biến $$x_1, x_2, x_3$$. Khi chọn tập huấn luyện kích thước $$m = 3$$ (có $$\binom{8}{3} = 56$$ tập mẫu) rồi tăng lên $$m = 4$$ ($$\binom{8}{4} = 70$$ tập mẫu), xác suất đạt độ sai lệch thấp tăng rõ rệt:
- Với $$m = 3$$: $$P(\operatorname{error} < 0{,}4) = \frac{52}{56} = 0{,}929$$; $$P(\operatorname{error} < 0{,}3) = \frac{28}{56} = 0{,}5$$; $$P(\operatorname{error} = 0) = \frac{12}{56} = 0{,}214$$.
- Với $$m = 4$$: $$P(\operatorname{error} < 0{,}4) = \frac{69}{70} = 0{,}986$$; $$P(\operatorname{error} < 0{,}3) = \frac{53}{70} = 0{,}757$$; $$P(\operatorname{error} = 0) = \frac{29}{70} = 0{,}414$$.

## Khả năng học được và Định lý Haussler

Với tập mẫu $$S \in \mathcal{S}(m, c)$$, gọi $$\mathcal{H}^c(S) = \{h \in \mathcal{H} : h(x_i) = c(x_i),\; \forall x_i \in S\}$$ là tập các giả thuyết nhất quán với $$S$$, và $$\mathcal{B}_\varepsilon^c = \{h \in \mathcal{H} : \operatorname{error}_c(h) \ge \varepsilon\}$$ là tập các giả thuyết "yếu kém".

**Định nghĩa 2:** $$\mathcal{C}$$ có khả năng học được nhờ $$\mathcal{H}$$ nếu với mọi $$0 < \varepsilon, \delta < 1$$, tồn tại $$m_0(\varepsilon, \delta)$$ sao cho với $$m > m_0$$:
$$P\bigl(\{S \in \mathcal{S}(m, c) : \mathcal{H}^c(S) \cap \mathcal{B}_\varepsilon^c = \emptyset\}\bigr) > 1 - \delta.$$

Thuật toán $$\mathcal{L}$$ được gọi là *"học sinh gương mẫu"* (*consistent learner*) nếu luôn chọn được $$h = \mathcal{L}(S) \in \mathcal{H}^c(S)$$ (sai lệch bằng $$0$$ trên tập huấn luyện $$S$$).

- **Định lý 1:** Nếu $$\mathcal{C}$$ có khả năng học được nhờ $$\mathcal{H}$$ và $$\mathcal{L}$$ là học sinh gương mẫu thì $$\mathcal{L}$$ là thuật toán học PAC.
- **Định lý 2 (Haussler, 1988):** Nếu $$\mathcal{H} = \mathcal{C}$$ là tập **hữu hạn** thì $$\mathcal{H}$$ là tập **có thể học được**. *(Trong phần sau sẽ xét các tập giả thuyết vô hạn phần tử.)*
