---
layout: pi_article
issue_slug: "tap2-so11"
volume: 2
issue: 11
year: 2018
slug: "02-mo-hinh-toan-hoc-cua-ti-le-gioi"
section: "Toán học và Đời sống"
title: "Mô hình toán học của tỉ lệ giới trong tự nhiên"
author: "Nguyễn Hoàng Vũ"
pages: "10–16"
lang: vi
permalink: /pi/tap2-so11/02-mo-hinh-toan-hoc-cua-ti-le-gioi/
---

## 1. Nguyên lý Fisher

Từ năm 1859 trong *Nguồn gốc các loài*, Charles Darwin đã nhận xét rằng nhiều loài sinh vật lưỡng bội có tỉ lệ giới tính khi sinh xấp xỉ $$1 : 1$$. Năm 1930, nhà thống kê học và di truyền học **Ronald Fisher** (1890–1962) giải thích hiện tượng này bằng **nguyên lý Fisher**: nếu trong quần thể số con đực nhiều hơn con cái, mỗi con cái trung bình sẽ truyền lại nhiều gen hơn cho thế hệ sau so với mỗi con đực; do đó chọn lọc tự nhiên ưu tiên các cá thể sinh nhiều con cái hơn cho tới khi tỉ lệ cân bằng trở lại mức $$1 : 1$$.

![Mô hình truyền gen 3 thế hệ của Ronald Fisher](/public/pi/tap2-so11/figures/fisher-sex-ratio-model.svg)

## 2. Phương trình Shaw–Mohler và mở rộng của Bodmer–Edwards

Xét ba thế hệ liên tiếp $$P$$ (bố mẹ), $$G_1$$ (con) và $$G_2$$ (cháu). Giả sử một cá thể ở $$P$$ sinh $$n$$ con với tỉ lệ đực $$x$$, trong khi tỉ lệ đực chung ở $$G_1$$ là $$X$$ (với $$NX$$ con đực và $$N(1-X)$$ con cái). Tỉ lệ đóng góp di truyền của cá thể $$P$$ sang thế hệ $$G_2$$ (độ đo cạnh tranh di truyền $$C$$) là:

$$C = \frac{1}{4}\left[\frac{nx}{NX} + \frac{n(1-x)}{N(1-X)}\right] = \frac{1}{4}\left(\frac{m}{M} + \frac{f}{F}\right)$$

trong đó $$m, f$$ là tỉ lệ con đực, con cái của cá thể đang xét và $$M, F$$ là giá trị trung bình quần thể. Khi chuẩn hóa, ta thu được **phương trình Shaw–Mohler**:

$$W = \frac{1}{2}\left(\frac{f}{F} + \frac{m}{M}\right).$$

Nếu tỉ lệ giới cân bằng ($$X = \frac{1}{2}$$) thì $$C = \frac{n}{2N}$$ độc lập với $$x$$. Năm 1960, Bodmer và Edwards mở rộng mô hình khi chi phí tài nguyên sinh sản của con cái gấp $$c$$ lần con đực (ràng buộc $$cf + m = r$$), cho thấy tiến hóa cân bằng **tổng đầu tư tài nguyên** cho hai giới thay vì chỉ đếm số lượng cá thể.
