---
layout: pi_article
issue_slug: "tap6-so06"
volume: 6
issue: "6"
year: 2022
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "58–59"
lang: vi
permalink: /pi/tap6-so06/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong cuộc thi “Ngày hội Toán học” lần thứ 32 đăng trong số báo 3/2022.

**OC4.** *(Lớp 6)* Trong một cửa hàng bán đồ trang sức có bày $$15$$ viên kim cương. Bên cạnh chúng là các tấm biển chỉ trọng lượng, có ghi $$1, 2, \ldots, 15$$ carat. Người bán có một chiếc cân chảo và bốn quả cân nặng $$1, 2, 4$$ và $$8$$ carat. Người mua chỉ được phép cân theo cách như sau: đặt một trong những viên kim cương lên một bên của chiếc cân, các quả cân lên bên kia và kiểm tra xem cân có thăng bằng không. Tuy nhiên, với mỗi lần mượn một quả cân, bạn cần phải trả cho người bán $$100$$ đồng. Nếu quả cân được lấy ra khỏi cân và không tham gia vào lần cân tiếp theo thì người bán sẽ thu lại nó. Hỏi số tiền ít nhất bạn phải trả để kiểm tra trọng lượng của tất cả các viên kim cương là bao nhiêu?

*Lời giải.* Trước mỗi lần cân, để cân một trọng lượng mới, chúng ta cần mượn thêm hoặc trả lại người bán một hoặc nhiều quả cân. Do đó, chúng ta cần mượn và trả tổng cộng ít nhất $$15$$ quả cân. Đồng thời, sau lần cân cuối cùng, chúng ta còn lại ít nhất một quả cân. Như vậy trong $$15$$ lần mượn, trả này thì tổng số quả cân mượn nhiều hơn tổng số quả cân trả. Điều này có nghĩa là chúng ta đã mượn ít nhất $$8$$ quả cân, do đó phải trả cho người bán ít nhất là $$800$$ đồng.

Có thể dùng đúng $$800$$ đồng để kiểm tra trọng lượng của tất cả các viên kim cương như sau:

| Khối lượng mượn | Khối lượng trả | Cách cân | Tổng số tiền |
|---|---|---|---|
| $$1$$ | | $$1 \stackrel{?}{=} 1$$ | $$100$$ |
| $$2$$ | | $$1 + 2 \stackrel{?}{=} 3$$ | $$200$$ |
| | $$1$$ | $$2 \stackrel{?}{=} 2$$ | $$200$$ |
| $$4$$ | | $$2 + 4 \stackrel{?}{=} 6$$ | $$300$$ |
| $$1$$ | | $$1 + 2 + 4 \stackrel{?}{=} 7$$ | $$400$$ |
| | $$2$$ | $$1 + 4 \stackrel{?}{=} 5$$ | $$400$$ |
| | $$1$$ | $$4 \stackrel{?}{=} 4$$ | $$400$$ |
| $$8$$ | | $$4 + 8 \stackrel{?}{=} 12$$ | $$500$$ |
| $$1$$ | | $$1 + 4 + 8 \stackrel{?}{=} 13$$ | $$600$$ |
| $$2$$ | | $$1 + 2 + 4 + 8 \stackrel{?}{=} 15$$ | $$700$$ |
| | $$1$$ | $$2 + 4 + 8 \stackrel{?}{=} 14$$ | $$700$$ |
| | $$4$$ | $$2 + 8 \stackrel{?}{=} 10$$ | $$700$$ |
| $$1$$ | | $$1 + 2 + 8 \stackrel{?}{=} 11$$ | $$800$$ |
| | $$2$$ | $$1 + 8 \stackrel{?}{=} 9$$ | $$800$$ |
| | $$1$$ | $$8 \stackrel{?}{=} 8$$ | $$800$$ |

Vậy số tiền ít nhất phải trả là $$800$$ đồng.

---

**OC5.** *(Lớp 7)* Cho tam giác đều $$ABC$$. Lấy điểm $$K$$ trên cạnh $$AB$$, điểm $$L$$ và $$M$$ trên cạnh $$BC$$ (điểm $$L$$ nằm trên đoạn $$BM$$) sao cho $$KL = KM$$, $$BL = 2$$, $$AK = 3$$. Tìm độ dài đoạn $$CM$$.

![Hình minh họa bài OC5](/public/pi/tap6-so06/figures/fig34-oc5.svg)

*Lời giải.* Ta lấy điểm $$T$$ trên đoạn $$MC$$ sao cho $$MT = 2$$. Từ giả thiết $$KL = KM$$ ta có $$\angle BLK = \angle TMK$$. Do đó $$\triangle BLK = \triangle TMK$$ (c.g.c), suy ra $$KB = KT$$. Hơn nữa theo giả thiết $$\angle B = 60^\circ$$, ta nhận được tam giác $$KBT$$ đều. Vì vậy $$BK = BT$$, do đó $$TC = KA = 3$$. Ta thu được kết quả $$CM = MT + TC = 2 + 3 = 5$$.

---

**OC6.** *(Lớp 7)* Năm người bạn đi đến một bờ sông và tìm được một chiếc thuyền có thể chở được cả năm người. Họ quyết định chơi chèo thuyền, mỗi lần một nhóm gồm một hoặc nhiều người sẽ chèo từ bờ này sang bờ bên kia. Liệu các bạn có thể tổ chức chèo thuyền sao cho mọi nhóm người có thể chọn ra từ năm người này đều cùng nhau chèo thuyền qua sông đúng một lần? (Sau khi kết thúc cuộc chơi không nhất thiết phải đưa thuyền và tất cả mọi người quay về bờ nơi xuất phát)

*Lời giải.* Ta sẽ chứng tỏ bằng phản chứng rằng không thể tổ chức chèo thuyền thỏa mãn điều kiện đầu bài. Thật vậy, giả sử, trái lại, có thể thực hiện được.

Có thể chọn ra tổng cộng $$2^5 - 1 = 31$$ nhóm người (khác rỗng) trong số $$5$$ người bạn. Như vậy thuyền phải đi qua sông $$31$$ lần, tức là khi kết thúc cuộc chơi, thuyền sẽ ở bờ sông đối diện. Giả sử một người $$X$$, đi trên chuyến cuối cùng qua sông, khi đó $$X$$ sẽ phải đi một *số lẻ chuyến* vì người này ở bờ đối diện sau khi cuộc chơi kết thúc.

Mặt khác, số nhóm người chứa $$X$$ bằng số cách chọn một tập con của tập $$4$$ người còn lại và bằng $$2^4 = 16$$. Như vậy $$X$$ phải đi thuyền đúng $$16$$ lần. Điều này dẫn đến mâu thuẫn. Ta nhận được điều cần chứng minh.

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic Toán học của Hà Lan năm học 2020 – 2021. Các bài toán này phù hợp với trình độ học sinh khối 6 – 8.

**OC13.** Bằng cách thay mỗi dấu $$*$$ trong biểu thức

$$1 * 2 * 3 * 4 * 5 * \cdots * 2019 * 2020$$

bởi dấu $$+$$ hoặc dấu $$-$$, ta được một phép tính. Hãy thay các dấu $$+$$ và $$-$$ vào như vậy để kết quả của phép tính nhận được là dương và nhỏ nhất có thể.

**OC14.** Hình chữ nhật $$ABCD$$ được chia nhỏ thành bốn hình chữ nhật như trong hình vẽ bên dưới. Diện tích hình chữ nhật $$AEIG$$ bằng $$3$$, diện tích hình chữ nhật $$EBHI$$ bằng $$5$$ và diện tích hình chữ nhật $$IHCF$$ bằng $$12$$. Hỏi diện tích của hình bình hành $$AHJF$$ bằng bao nhiêu?

![Hình minh họa bài OC14](/public/pi/tap6-so06/figures/fig35-oc14.svg)

**OC15.** Chúng ta xét các hàng ngang gồm $$2020$$ đồng tiền xu, mỗi đồng có mệnh giá $$1$$, $$2$$ hoặc $$3$$. Biết rằng:

- Giữa hai đồng xu mệnh giá $$1$$ luôn có ít nhất một đồng xu khác;
- Giữa hai đồng xu mệnh giá $$2$$ luôn có ít nhất hai đồng xu khác;
- Giữa hai đồng xu mệnh giá $$3$$ luôn có ít nhất ba đồng xu khác.

Hỏi có bao nhiêu hàng khác nhau gồm $$2020$$ đồng xu thỏa mãn các điều kiện trên?
