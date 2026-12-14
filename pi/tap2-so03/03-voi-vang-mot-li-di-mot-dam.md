---
layout: pi_article
issue_slug: "tap2-so03"
volume: 2
issue: 3
year: 2018
slug: "03-voi-vang-mot-li-di-mot-dam"
section: "Giải toán cùng bạn"
title: "Vội vàng một li, đi một dặm"
author: "Hạ Vũ Anh, Nguyễn Khắc Minh"
pages: "13–15"
lang: vi
permalink: /pi/tap2-so03/03-voi-vang-mot-li-di-mot-dam/
---

Thông qua các lời giải của bài **P121** (*Tạp chí Pi* Tập 1, số tháng 12/2017), bài viết trao đổi về sự cẩn trọng trong chứng minh hình học THCS. Ký hiệu $$d(X, YZ)$$ là khoảng cách từ điểm $$X$$ đến đường thẳng $$YZ$$.

**Bài toán P121.** *Cho $$M$$ là trung điểm của cạnh huyền $$AB$$ của tam giác vuông $$ABC$$. Trên cạnh góc vuông $$CB$$, lấy điểm $$P$$ sao cho $$CP : PB = 1 : 2$$. Một đường thẳng đi qua $$B$$ cắt các đoạn thẳng $$AC, AP$$ và $$PM$$ tương ứng tại $$X, Y$$ và $$Z$$. Chứng minh rằng phân giác trong của góc $$\angle PZY$$ đi qua điểm $$C$$ khi và chỉ khi phân giác trong của góc $$\angle PYX$$ đi qua $$C$$.*

![Hình minh họa lời giải bài toán P121](/public/pi/tap2-so03/figures/p121-triangle-bisectors.svg)

## Lời giải 1 (Dựng giao điểm $$T = MP \cap AC$$ và trung điểm $$N$$ của $$BC$$)

Gọi $$T$$ là giao điểm của $$MP$$ và $$AC$$, $$N$$ là trung điểm của $$BC$$. Khi đó $$MN$$ là đường trung bình của $$\triangle ABC$$ nên $$MN \parallel AC$$ và $$\frac{MN}{AC} = \frac{1}{2}$$. Suy ra $$\triangle MNP$$ vuông tại $$N$$. Vì $$\frac{PC}{PB} = \frac{1}{2}$$ nên $$NC = 3NP$$, suy ra:

$$\frac{PN}{PC} = \frac{PN}{NC - NP} = \frac{1}{2} = \frac{MN}{AC}.$$

Do đó $$\triangle MNP \sim \triangle ACP$$, kéo theo $$\angle APC = \angle MPN = \angle TPC$$. Vậy $$PC$$ là phân giác trong của $$\angle TPA$$, nên $$d(C, PA) = d(C, PT)$$, hay $$d(C, PY) = d(C, PZ)$$. Vì $$Z, Y, X$$ thẳng hàng và $$C$$ nằm trong cả hai góc $$\angle PZY$$ và $$\angle PYX$$, ta có:

$$C \text{ thuộc phân giác trong } \angle PZY \iff d(C, PZ) = d(C, YX) \iff d(C, PY) = d(C, YX) \iff C \text{ thuộc phân giác trong } \angle PYX.$$

## Lời giải 2 (Dựng trung điểm $$N$$ của $$PB$$)

Gọi $$N$$ là trung điểm $$PB$$ thì $$CP = PN = NB$$. Vì $$CM = MB$$ nên $$\triangle MCP = \triangle MBN$$ (c.g.c), suy ra $$MP = MN$$ và $$\angle MPN = \angle MNP$$. Lại có $$MN$$ là đường trung bình của $$\triangle APB$$ nên $$MN \parallel AP$$, kéo theo $$\angle MNP = \angle APC$$. Do đó $$\angle APC = \angle CPt$$ (với $$Pt$$ là tia đối của tia $$PM$$), chứng tỏ $$PC$$ là phân giác trong $$\angle APt$$ và cho ngay $$d(C, PY) = d(C, PZ)$$.

*Lưu ý sư phạm:* Một số lời giải gửi về bị nhầm lẫn khi gọi tên các điểm trong chứng minh. Dù có thể coi là lỗi đánh máy, nhưng về mặt toán học chặt chẽ thì kết luận bị sai nếu tên điểm trùng với điểm khác trên hình.

## Lời giải 3 (Tối giản kiến thức — chỉ cần trọng tâm và tam giác cân)

Lấy $$T$$ đối xứng với $$A$$ qua $$C$$. Khi đó $$BC$$ là trung tuyến của $$\triangle ABT$$, mà $$PB : PC = 2 : 1$$ nên $$P$$ là trọng tâm $$\triangle ABT$$. Vì $$M$$ là trung điểm $$AB$$ nên $$T, P, M$$ thẳng hàng (tức $$T, P, M, Z$$ thẳng hàng). Hơn nữa $$BC \perp AC$$ nên $$BC$$ là trung trực của $$AT$$, suy ra $$\triangle APT$$ cân tại $$P$$ và $$PC$$ là phân giác của $$\angle APT$$, dẫn tới $$d(C, PY) = d(C, PZ)$$ một cách trực tiếp và ngắn gọn nhất.
