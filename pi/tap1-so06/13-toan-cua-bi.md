---
layout: pi_article
issue_slug: "tap1-so06"
volume: 1
issue: 6
year: 2017
slug: "13-toan-cua-bi"
section: "Toán của Bi"
title: "Chiếc cân thăng bằng và Trò chơi Nim"
author: "Vũ Văn Luân, Hoàng Quế Hường"
pages: "59-62"
lang: vi
permalink: /pi/tap1-so06/13-toan-cua-bi/
---

## Chiếc cân thăng bằng

*Vũ Văn Luân*

Một hôm, Bi ở nhà bán hàng giúp bố mẹ. Có một khách hàng tới mua 3 kg kẹo. Bi nhanh nhẹn đặt cân và lấy ra đúng 3 kg kẹo ngọt cho vị khách.

“Bi giỏi quá, đã biết dùng cân bán hàng rồi đó.” – Ông của Bi nói.

Bi thích thú nói với ông rằng cân thật là đơn giản. Chúng ta chỉ cần lấy một lượng kẹo ngọt nhất định đặt lên đĩa cân sao cho chiếc kim chỉ đúng số kg cần lấy. Như hình trên, có 3 kg kẹo ngọt ở trên đĩa cân. Tuy nhiên, ông hỏi Bi: “*Nếu chỉ được sử dụng một chiếc cân thăng bằng, cháu có thể lấy ra đúng 3 kg kẹo ngọt trong một hộp 24 kg kẹo ngọt?*”.

Thấy mặt Bi ngơ ngác như chưa biết chiếc cân thăng bằng như thế nào, ông liền giải thích:

“Cân thăng bằng là một loại cân dùng để so sánh khối lượng hai vật nặng đặt ở hai bên đĩa cân. Chiếc cân chỉ cho biết vật nào nặng hơn, nhẹ hơn hoặc hai vật nặng bằng nhau, chứ không cho biết hai vật nặng bao nhiêu kg”.

Bi suy nghĩ một lúc, rồi nói với ông rằng như vậy thì cháu cần một bên đĩa cân đã có một vật nặng có khối lượng đúng 3 kg.

“Cháu hãy chia số kẹo trong hộp thành những phần bằng nhau”, ông cho Bi lời khuyên. Bi tính nhẩm 24 chia 2 được 12, 12 chia 2 được 6 và 6 chia 2 được 3. Mọi chuyện đã sáng tỏ.

![Ba lần cân chia đôi để lấy 3 kg từ 24 kg](/public/pi/tap1-so06/figures/can-thang-bang.svg)

**Bài toán 1.** *Chỉ sử dụng bốn quả cân 1 kg, 2 kg, 4 kg và 8 kg chúng ta có thể cân được những vật có khối lượng bằng bao nhiêu?*

Bi thấy rằng để cân được các vật có khối lượng khác nhau, chúng ta chỉ cần xếp các quả cân lên một đĩa cân theo những cách khác nhau. Và Bi nhẩm được có: $$4 + 6 + 4 + 1 = 15$$ cách.

- Đặt 1 quả cân: Có 4 cách: 1 kg, 2 kg, 4 kg, 8 kg.
- Đặt 2 quả cân: Có 6 cách: 3 kg, 5 kg, 6 kg, 9 kg, 10 kg, 12 kg.
- Đặt 3 quả cân: Có 4 cách: 7 kg, 11 kg, 13 kg, 14 kg.
- Đặt 4 quả cân: Có 1 cách: 15 kg.

**Bài toán 2.** *Sử dụng 3 vật nặng $$A, B, C$$ có khối lượng nguyên là bao nhiêu để có thể cân được tất cả các vật có khối lượng nguyên từ 1 kg tới 13 kg?*

Giả sử 3 vật nặng $$A, B, C$$ có khối lượng tương ứng là $$a, b, c$$.

Bi nhẩm rằng nếu dùng 1 vật nặng chúng ta chỉ có thể cân tối đa 3 khối lượng khác nhau ($$a, b, c$$). Kết hợp 2 vật nặng, chúng ta chỉ có thể cân tối đa 3 khối lượng khác nhau ($$a + b, b + c, c + a$$), còn nếu dùng cả 3 vật nặng, chúng ta có thể cân được khối lượng $$(a + b + c)$$. Như vậy thì chỉ có thể cân tối đa 7 khối lượng khác nhau trong khi có tới 13 khối lượng khác nhau từ 1 kg tới 13 kg. Ông nhắc Bi: “*Cháu có thể đặt các quả cân ở cả hai đĩa cân*”.

Chúng ta có thể cân được nhiều khối lượng khác nhau dựa vào cách để những vật nặng ở các đĩa cân khác nhau. Thật vậy, trong bài toán này, sử dụng các vật nặng có khối lượng 1 kg, 3 kg và 9 kg chúng ta có thể cân được tất cả các khối lượng nguyên trong khoảng từ 1 kg tới 13 kg như sau:

- $$1\text{ kg}$$
- $$2\text{ kg} = 3\text{ kg} - 1\text{ kg}$$
- $$3\text{ kg}$$
- $$4\text{ kg} = 3\text{ kg} + 1\text{ kg}$$
- $$5\text{ kg} = 9\text{ kg} - 3\text{ kg} - 1\text{ kg}$$
- $$6\text{ kg} = 9\text{ kg} - 3\text{ kg}$$
- $$7\text{ kg} = 9\text{ kg} + 1\text{ kg} - 3\text{ kg}$$
- $$8\text{ kg} = 9\text{ kg} - 1\text{ kg}$$
- $$9\text{ kg}$$
- $$10\text{ kg} = 9\text{ kg} + 1\text{ kg}$$
- $$11\text{ kg} = 9\text{ kg} + 3\text{ kg} - 1\text{ kg}$$
- $$12\text{ kg} = 9\text{ kg} + 3\text{ kg}$$
- $$13\text{ kg} = 9\text{ kg} + 3\text{ kg} + 1\text{ kg}$$

Cân với chiếc cân thăng bằng thật thú vị đúng không các bạn? Các bạn hãy thử sức với mấy bài toán với chiếc cân thăng bằng nhé.

- **Bài 1.** Sử dụng 4 quả cân nào để có thể cân được tất cả các vật có khối lượng trong khoảng từ 1 kg tới 40 kg?
- **Bài 2.** Trong 9 đồng xu, có 8 đồng xu thật và 1 đồng xu giả nhẹ hơn. Hãy xác định đồng xu giả với chỉ 2 lần cân bằng chiếc cân thăng bằng.
- **Bài 3.** Sử dụng chiếc cân thăng bằng để lấy được 9 kg kẹo ngọt trong gói kẹo 24 kg.

---

## Trò chơi Nim

*Hoàng Quế Hường*

### Trò chơi số 1
*Chuẩn bị:* 20 que tính (hoặc hạt đậu, sỏi, ...).

*Luật chơi:*
1. Hai người chơi lần lượt lấy 1, 2 hoặc 3 que tính.
2. Người chơi nào lấy được một hoặc những que tính cuối cùng, người chơi đó giành chiến thắng.

### Trò chơi số 2
*Chuẩn bị:* Giấy và bút.

*Luật chơi:*
1. Trò chơi bắt đầu với tổng bằng 0.
2. Hai người chơi lần lượt cộng thêm 1, 2, 3 hoặc 4 vào tổng đó.
3. Người chơi nào đưa tổng đến 20 trước, người chơi đó giành chiến thắng.

### Trò chơi số 3
*Chuẩn bị:* 12 đồng xu.

*Luật chơi:*
1. Xếp 12 đồng xu thành ba nhóm, với số đồng xu của mỗi nhóm lần lượt là 3, 4 và 5.
2. Hai người chơi lần lượt lấy một số đồng xu bất kỳ thuộc cùng một nhóm.
3. Người chơi nào lấy được đồng xu cuối cùng, người chơi đó giành chiến thắng.

### Trò chơi số 4
*Chuẩn bị:* 16 que diêm.

*Luật chơi:*
1. Xếp 16 que diêm thành 4 hàng với số que diêm ở mỗi hàng lần lượt là 1, 3, 5 và 7 que.
2. Hai người chơi lần lượt lấy một số que diêm bất kỳ cùng nằm trên một hàng.
3. Người chơi lấy que diêm cuối cùng là người thua cuộc.

![16 que diêm xếp thành 4 hàng 1, 3, 5, 7](/public/pi/tap1-so06/figures/nim-que-diem.svg)

### Trò chơi số 5
*Chuẩn bị:* Giấy và bút.

*Luật chơi:*
1. Vẽ lên giấy 12 hình tròn (xem hình minh họa).
2. Hai người chơi lần lượt loại bỏ một hoặc một số hình tròn ở cùng một hàng hoặc một cột (không nhất thiết cạnh nhau) trên mảnh giấy đó.
3. Người chơi loại bỏ hình tròn cuối cùng là người thua cuộc.

![12 hình tròn xếp 3 hàng 3, 4, 5](/public/pi/tap1-so06/figures/nim-12-hinh-tron.svg)

### Trò chơi số 6
*Chuẩn bị:* Giấy và bút.

*Luật chơi:*
1. Vẽ lên giấy 10 hình tròn cách đều nhau thẳng hàng. Các hình tròn được đánh số từ 1 đến 10.
2. Hai người chơi luân phiên nhau loại bỏ các hình tròn. Mỗi người, ở lượt của mình, có quyền loại bỏ một hoặc hai hình tròn. Nếu người chơi loại bỏ hai hình tròn thì hai số đánh ở hai hình tròn ấy phải là hai số tự nhiên liên tiếp.
3. Người chơi loại bỏ hình tròn cuối cùng là người giành chiến thắng.

![10 hình tròn đánh số từ 1 đến 10](/public/pi/tap1-so06/figures/nim-10-hinh-tron.svg)
