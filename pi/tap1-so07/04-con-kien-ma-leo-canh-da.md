---
layout: pi_article
issue_slug: "tap1-so07"
volume: 1
issue: 7
year: 2017
slug: "04-con-kien-ma-leo-canh-da"
section: "Giải toán cùng bạn"
title: "Con kiến mà leo cành đa"
author: "Thầy giáo làng"
pages: "16–18"
lang: vi
permalink: /pi/tap1-so07/04-con-kien-ma-leo-canh-da/
---

Khi làm Toán, bước **dự đoán kết quả** bằng cách xét các tình huống *"tầm thường"* nhất (ít dữ kiện nhất, vị trí đặc biệt nhất) thường mở ra chìa khóa cho lời giải tổng quát. Ta cùng phân tích công đoạn **dự đoán – chứng minh – khái quát** qua hai bài toán về đàn kiến.

![Minh họa bài toán con kiến trên cành đa 2m và trên bàn cờ m×m](/public/pi/tap1-so07/figures/ants-on-branch-and-grid.svg)

## Bài 1: Con kiến mà leo cành đa

**Đề bài.** Trên một cành cụt của cây đa dài $$2\,\text{m}$$ có $$2017$$ con kiến. Ở hai đầu cành có bôi thuốc diệt kiến, con nào chạm phải đầu cành là chết. Các con kiến bò với tốc độ đều $$1\,\text{m/phút}$$; khi hai con bò ngược chiều gặp nhau, mỗi con quay phắt lại và tiếp tục bò. Hỏi sau bao lâu kể từ khi bắt đầu bò thì không còn con nào sống sót?

### Dự đoán và lời giải
- Thử với 1 con kiến ở sát một đầu mút và bò về đầu mút kia: mất tối đa $$2$$ phút.
- Thử với 2 con kiến ở hai đầu mút bò ngược chiều nhau: sau $$1$$ phút chúng gặp nhau ở giữa cành, quay đầu và mất thêm $$1$$ phút nữa để đi hết cành — tổng cộng vẫn là $$2$$ phút!

**Ý tưởng then chốt:** Nếu ta không phân biệt danh tính từng con kiến, việc hai con kiến chạm nhau rồi đồng thời quay đầu **hoàn toàn tương đương** với việc chúng tiếp tục đi xuyên qua nhau mà không đổi hướng. Khi đó, mỗi con kiến đi thẳng một mạch với vận tốc $$1\,\text{m/phút}$$ trên đoạn dài $$2\,\text{m}$$, nên sau tối đa $$2$$ phút chắc chắn không còn con kiến nào trên cành.

## Bài toán 2: Kiến bò trên bàn cờ (IMO Shortlist 2011, C5)

**Đề bài.** Có một bảng ô vuông đơn vị gồm $$m$$ hàng, $$m$$ cột, tại tâm một số ô có đặt tối đa một con kiến. Lúc $$t = 0$$, các con kiến bắt đầu bò song song với một cạnh của bảng với tốc độ đều $$1$$ đơn vị/phút. Khi hai con kiến đi ngược chiều gặp nhau, mỗi con quay $$90^\circ$$ sang phải và tiếp tục bò. Khi nhiều hơn hai con kiến gặp nhau cùng lúc, hoặc hai con đi theo hai hướng vuông góc gặp nhau, chúng vẫn đi thẳng không đổi hướng. Con kiến nào chạm cạnh ngoài cùng của bảng sẽ bị chết. Hãy xác định thời điểm muộn nhất có thể mà trong bảng còn kiến, hoặc chỉ ra trường hợp vĩnh viễn tồn tại kiến.

### Dự đoán qua trường hợp đơn giản
- **1 con kiến:** Bò thẳng từ tâm một ô ở sát biên qua hết bảng mất $$\left(m - \frac{1}{2}\right)$$ phút.
- **2 con kiến:** Đặt một con ở góc đông-nam bò sang tây, một con ở góc tây-nam bò sang đông. Chúng gặp nhau ở giữa cạnh dưới lúc $$t = \frac{m-1}{2}$$, rồi con hướng lên bắc bò thêm $$m - \frac{1}{2}$$ phút nữa. Tổng thời gian tồn tại là:
  $$\frac{m - 1}{2} + \left(m - \frac{1}{2}\right) = \frac{3m}{2} - 1\text{ phút}.$$

Ta dự đoán trong mọi trường hợp, sau thời điểm $$\frac{3m}{2} - 1$$ phút sẽ không còn con kiến nào sống sót.

### Chứng minh

Nhận xét tương tự Bài 1: khi hai con kiến đi ngược chiều gặp nhau, vì vai trò của chúng như nhau sau va chạm nên ta có thể xem như cả hai **cùng quay phải $$90^\circ$$** hoặc **cùng quay trái $$90^\circ$$** tùy ý mà không làm thay đổi tập vị trí và hướng bò của đàn kiến.

Do đó, ta phân loại các con kiến ngay từ đầu theo hai cách:
- **Cách 1:** Loại **ĐB** (luôn đi về hướng Đông hoặc Bắc, tức mỗi khi đối đầu sẽ rẽ sang Đông hoặc Bắc) và loại **TN** (luôn đi về Tây hoặc Nam).
- **Cách 2:** Loại **ĐN** (luôn quay về Đông hoặc Nam) và loại **BT** (luôn quay về Bắc hoặc Tây).

Chọn hệ tọa độ sao cho các đỉnh của bảng ô vuông là $$(0, 0)$$, $$(m, 0)$$, $$(m, m)$$, $$(0, m)$$. Tại thời điểm $$t$$:
- Mọi con kiến ĐB đều đã dịch chuyển tổng cộng $$t$$ đơn vị theo hướng $$x + y$$ tăng, nên đã rời khỏi miền $$\{(x, y) : x + y < t + 1\}$$.
- Mọi con kiến TN đều đã rời khỏi miền $$\{(x, y) : x + y > 2m - t - 1\}$$.
- Tương tự với phân loại ĐN và BT, mọi cuộc đối đầu tại thời điểm $$t$$ chỉ có thể xảy ra trong miền $$\{\lvert x - y \rvert \le m - t - 1\}$$.

Tóm lại, tại thời điểm $$t$$, mọi cuộc đối đầu chỉ có thể diễn ra trong vùng:
$$B(t) = \{(x, y) : t + 1 \le x + y \le 2m - t - 1\} \cap \{\lvert x - y \rvert \le m - t - 1\}.$$

Giả sử một con kiến ĐB có cuộc đối đầu cuối cùng tại điểm $$(x, y) \in B(t)$$ ở thời điểm $$t$$. Khi đó $$x + y \ge t + 1$$ và $$x - y \ge -(m - t - 1)$$, suy ra:
$$x \ge \frac{(t + 1) - (m - t - 1)}{2} = t + 1 - \frac{m}{2}.$$
Do tính đối xứng, ta cũng có:
$$y \ge t + 1 - \frac{m}{2}.$$
Sau cuộc đối đầu cuối cùng này, con kiến ĐB đi thẳng tới cạnh phải hoặc cạnh trên của bảng, mất thêm không quá $$m - \min\{x, y\}$$ phút. Vậy tổng thời gian tồn tại của nó không vượt quá:
$$t + (m - \min\{x, y\}) \le t + m - \left(t + 1 - \frac{m}{2}\right) = \frac{3m}{2} - 1.$$
Trường hợp con kiến TN hoàn toàn đối xứng, và con kiến không gặp cuộc đối đầu nào chỉ tồn tại tối đa $$m - \frac{1}{2} < \frac{3m}{2} - 1$$ phút.

**Kết luận:** Trong mọi trường hợp, chậm nhất sau phút thứ $$\frac{3m}{2} - 1$$ sẽ không còn con kiến nào trong bảng.
