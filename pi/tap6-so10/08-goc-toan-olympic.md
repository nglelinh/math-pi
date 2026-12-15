---
layout: pi_article
issue_slug: "tap6-so10"
volume: 6
issue: "10"
year: 2022
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic (Olympic Toán học Trẻ Estonia 2020–2021)"
author: "Nhiều tác giả"
pages: "52–53"
lang: vi
permalink: /pi/tap6-so10/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong kỳ thi Olympic Toán học của Hà Lan năm học 2020–2021 đăng trong số báo 6/2022.

## Lời giải các bài toán Olympic Hà Lan 2020–2021

**OC13.** Bằng cách thay mỗi dấu $$*$$ trong biểu thức

$$1 * 2 * 3 * 4 * 5 * \cdots * 2019 * 2020$$

bởi dấu $$+$$ hoặc dấu $$-$$, ta được một phép tính. Hãy thay các dấu $$+$$ và $$-$$ vào như vậy để kết quả của phép tính nhận được là dương và nhỏ nhất có thể.

*Lời giải.* Ta nhận xét rằng hai số $$a+b$$ và $$a-b$$ có cùng tính chẵn lẻ. Do đó dù thay các dấu $$, -$$ vào như thế nào thì kết quả của phép tính thu được cũng luôn chẵn vì có cùng tính chẵn lẻ với tổng:

$$1 + 2 + 3 + \cdots + 2019 + 2020 = 2021 \times 1010.$$

Như vậy nếu kết quả là số dương thì luôn lớn hơn hoặc bằng $$2$$. Để đạt được giá trị $$2$$, ta chia các số thành các nhóm gồm $$4$$ số liên tiếp và điền dấu để nhóm đầu tiên cho kết quả là $$2$$, các nhóm còn lại cho kết quả $$0$$:

$$(1 + 2 + 3 - 4) + (5 - 6 - 7 + 8) + \cdots + (2017 - 2018 - 2019 + 2020) = 2.$$

---

**OC14.** Hình chữ nhật $$ABCD$$ được chia nhỏ thành bốn hình chữ nhật như trong hình vẽ: diện tích hình chữ nhật $$AEIG$$ bằng $$3$$, diện tích hình chữ nhật $$EBHI$$ bằng $$5$$ và diện tích hình chữ nhật $$IHCF$$ bằng $$12$$. Hỏi diện tích của hình bình hành $$AHJF$$ bằng bao nhiêu?

*Lời giải.* Do $$S_{AHJF} = 2 S_{AHF}$$, ta chỉ cần tính diện tích tam giác $$AHF$$. Trước tiên ta có:

$$S_{GIFD} \times S_{EBHI} = (IG \times IF) \times (IE \times IH) = (IG \times IE) \times (IF \times IH) = S_{AEIG} \times S_{IHCF}.$$

Từ đó tính được $$S_{GIFD} = \frac{3 \times 12}{5} = \frac{36}{5}$$. Như vậy, ta biết diện tích hình chữ nhật $$ABCD$$:

$$S_{ABCD} = 3 + 5 + 12 + \frac{36}{5} = 27\frac{1}{5}.$$

Do đó, ta tính được:

$$S_{AHF} = S_{ABCD} - S_{AFD} - S_{FHC} - S_{ABH} = S_{ABCD} - \frac{S_{AEFD}}{2} - \frac{S_{IHCF}}{2} - \frac{S_{ABHG}}{2}$$

$$= 27\frac{1}{5} - \frac{51}{10} - 6 - 4 = 12\frac{1}{10}.$$

Như vậy diện tích hình bình hành $$AHJF$$ là $$24\frac{1}{5}$$.

---

**OC15.** Chúng ta xét các hàng ngang gồm $$2020$$ đồng tiền xu, mỗi đồng có mệnh giá $$1$$, $$2$$ hoặc $$3$$. Biết rằng:
- Giữa hai đồng xu mệnh giá $$1$$ luôn có ít nhất một đồng xu khác;
- Giữa hai đồng xu mệnh giá $$2$$ luôn có ít nhất hai đồng xu khác;
- Giữa hai đồng xu mệnh giá $$3$$ luôn có ít nhất ba đồng xu khác.

Hỏi có bao nhiêu hàng khác nhau gồm $$2020$$ đồng xu thỏa mãn các điều kiện trên?

*Lời giải.* Xét một dãy hàng ngang $$2020$$ đồng xu thỏa mãn các điều kiện của bài toán. Tạm thời bỏ đi các đồng xu mệnh giá $$3$$ (nếu có) ra khỏi hàng, ta nhận được các dãy các đồng xu liên tiếp, mỗi đồng có mệnh giá $$1$$ hoặc $$2$$ (chúng được ngăn cách nhau bởi các đồng xu mệnh giá $$3$$ ban đầu).

Nhận xét rằng một dãy các đồng xu liên tiếp như vậy (mỗi đồng có mệnh giá $$1$$ hoặc $$2$$) không chứa hai đồng mệnh giá $$2$$, vì nếu không khi đó, theo điều kiện thứ hai, giữa hai đồng mệnh giá $$2$$ liên tiếp có hai đồng mệnh giá $$1$$ đứng cạnh nhau, mâu thuẫn với điều kiện đầu tiên. Như vậy, một dãy liên tiếp các đồng xu mệnh giá nhỏ hơn $$3$$ chỉ có $$5$$ loại sau:

$$121; \; 12; \; 21; \; 1; \; 2.$$

Mà theo điều kiện thứ ba, giữa hai đồng mệnh giá $$3$$ có đúng ít nhất $$3$$ đồng xu khác, do đó trong $$5$$ loại trên thì $$4$$ loại sau không thể xuất hiện, nghĩa là giữa hai đồng mệnh giá $$3$$ liên tiếp có đúng $$3$$ đồng xu như sau: $$31213$$. Vì vậy dãy $$2020$$ đồng xu thỏa mãn đề bài sẽ có dạng:

$$\underbrace{\dots}_{\text{không chứa } 3} \;\; \underbrace{312131213\cdots 31213}_{k \text{ dãy } 3121 \text{ và thêm số } 3} \;\; \underbrace{\dots}_{\text{không chứa } 3}.$$

Do mỗi khúc ở đầu và cuối chứa không quá $$3$$ đồng xu nên chỉ có duy nhất một khả năng là $$k = 504$$ và tổng số đồng xu ở cả hai khúc đầu và cuối bằng $$3$$. Ta có $$10$$ lựa chọn cho khúc đầu và khúc cuối như sau:

| Khúc đầu | rỗng | $$1$$ | $$1$$ | $$2$$ | $$2$$ | $$12$$ | $$12$$ | $$21$$ | $$21$$ | $$121$$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Khúc cuối | $$121$$ | $$12$$ | $$21$$ | $$12$$ | $$21$$ | $$1$$ | $$2$$ | $$1$$ | $$2$$ | rỗng |

Như vậy có $$10$$ hàng khác nhau gồm $$2020$$ đồng xu thỏa mãn đầu bài.

---

## Các bài toán Olympic Toán học Trẻ Estonia 2020–2021

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic Toán học Trẻ của Estonia năm học 2020–2021. Các bài toán này phù hợp với trình độ học sinh Trung học cơ sở.

**OC22.** Tia phân giác tại đỉnh $$A$$ của tam giác $$ABC$$ cắt đường tròn ngoại tiếp tam giác $$ABC$$ tại điểm $$F$$ ($$F \ne A$$). Lấy điểm $$D$$ và $$E$$ lần lượt trên các cạnh $$AB$$ và $$AC$$ sao cho $$DE$$ song song với $$BC$$. Gọi $$G$$ và $$H$$ lần lượt là giao điểm của các tia $$FD$$ và $$FE$$ với đường tròn ngoại tiếp tam giác $$ABC$$ ($$G \ne F, H \ne F$$). Các đường tròn ngoại tiếp tam giác $$AGD$$ và $$AHE$$ cắt nhau tại điểm $$P$$ ($$P \ne A$$). Chứng minh rằng điểm $$P$$ nằm trên đường thẳng $$AF$$.

**OC23.** Tìm tất cả các số nguyên $$n \ge 3$$ sao cho có thể viết một số (không nhất thiết là số nguyên) vào mỗi đỉnh của một đa giác đều $$n$$ cạnh thỏa mãn cả hai điều kiện sau:
1. Với bất kỳ ba đỉnh liên tiếp theo chiều kim đồng hồ của đa giác, chứa các số $$x, y$$ và $$z$$ tương ứng, thì ta có $$x = \lvert y - z \rvert$$;
2. Tổng các số trong tất cả các đỉnh của đa giác bằng $$1$$.

**OC24.** Có một bộ $$8$$ quân cờ domino, mỗi quân gồm hai ô vuông đơn vị với số chấm lần lượt là: $$(0,1)$$, $$(0,2)$$, $$(1,2)$$, $$(2,2)$$, $$(3,3)$$, $$(4,4)$$, $$(5,5)$$, $$(6,6)$$ (cụ thể: một quân $$(0,1)$$, một quân $$(0,2)$$, một quân $$(1,2)$$, một quân $$(2,2)$$, một quân $$(3,3)$$, một quân $$(4,4)$$, một quân $$(5,5)$$, một quân $$(6,6)$$). Liệu có thể lát kín hoàn toàn một bảng vuông có kích thước $$4 \times 4$$ bằng những quân domino này sao cho tổng số chấm trên mỗi hàng, mỗi cột đều bằng nhau?
