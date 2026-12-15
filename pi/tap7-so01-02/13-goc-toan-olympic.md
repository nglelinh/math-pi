---
layout: pi_article
issue_slug: "tap7-so01-02"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "51–52"
lang: vi
permalink: /pi/tap7-so01-02/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong kỳ thi Olympic Toán học Trẻ của Estonia năm học 2020 – 2021, đăng trong số báo 10/2022.

**OC22.** Tia phân giác tại đỉnh $$A$$ của tam giác $$ABC$$ cắt đường tròn ngoại tiếp tam giác $$ABC$$ tại điểm $$F$$ ($$F \ne A$$). Lấy điểm $$D$$ và $$E$$ lần lượt trên các cạnh $$AB$$ và $$AC$$ sao cho $$DE$$ song song với $$BC$$. Gọi $$G$$ và $$H$$ lần lượt là giao điểm của các tia $$FD$$ và $$FE$$ với đường tròn ngoại tiếp tam giác $$ABC$$ ($$G \ne F, H \ne F$$). Các đường tròn ngoại tiếp tam giác $$AGD$$ và $$AHE$$ cắt nhau tại điểm $$P$$ ($$P \ne A$$). Chứng minh rằng điểm $$P$$ nằm trên đường thẳng $$AF$$.

![Hình bài OC22](/public/pi/tap7-so01-02/figures/fig29-oc22-duong-tron.svg)

*Lời giải.* Ta gọi $$K, L$$ lần lượt là giao điểm của $$AF$$ với $$BC, DE$$. Theo giả thiết $$AF$$ là phân giác của góc $$\angle BAC$$ nên ta có:

$$\angle AHF = \angle ACB + \angle BCF = \angle ACK + \angle KAC = 180^\circ - \angle AKC.$$

Mặt khác do $$DE$$ song song với $$BC$$ nên $$\angle ALE = \angle AKC$$. Từ đó ta suy ra $$\angle AHF$$ và $$\angle ALE$$ là bù nhau, tức là tứ giác $$AHEL$$ nội tiếp.

Chứng minh tương tự ta cũng có tứ giác $$AGDL$$ nội tiếp. Như vậy đường tròn ngoại tiếp hai tam giác $$AGD$$ và $$AHE$$ cùng đi qua điểm $$L$$ trên đường thẳng $$AF$$. Do đó $$L \equiv P$$ và ta có điều cần chứng minh.

**OC23.** Tìm tất cả các số nguyên $$n \ge 3$$ sao cho có thể viết một số thực vào mỗi đỉnh của một đa giác đều $$n$$ cạnh thỏa mãn cả hai điều kiện sau:
(1) Với bất kỳ ba đỉnh liên tiếp theo chiều kim đồng hồ của đa giác, chứa các số $$x, y$$ và $$z$$ tương ứng, thì ta có $$x = \lvert y - z \rvert$$;
(2) Tổng các số ở tất cả các đỉnh của đa giác bằng $$1$$.

*Lời giải.* Ta gọi các đỉnh của đa giác ngược chiều kim đồng hồ lần lượt là $$A_0, A_1, \dots, A_{n-1}$$. Giả sử có thể viết được các số như yêu cầu. Không mất tổng quát, giả sử số nhỏ nhất $$a$$ được viết ở đỉnh $$A_0$$. Gọi các số ở đỉnh $$A_{n-1}, A_{n-2}$$ lần lượt là $$b, c$$. Từ giả thiết, ta suy ra số ở đỉnh $$A_1$$ là $$b - a$$ và không nhỏ hơn $$a$$, tức là $$b \ge 2a$$. Như vậy, số ở đỉnh $$A_2$$ là $$(b - a) - a = b - 2a$$ và như vậy số ở đỉnh $$A_3$$ phải là $$(b - a) - (b - 2a) = a$$. Lý luận tương tự ta sẽ có số ở tất cả các đỉnh $$A_i$$, với $$i$$ chia hết cho $$3$$, đều bằng $$a$$; ở đây các chỉ số $$i$$ được xét theo modulo $$n$$ (nghĩa là $$A_{n+1} = A_1, A_{n+2} = A_2, \dots$$).

Như vậy nếu $$n$$ không chia hết cho $$3$$ thì ta có số ở đỉnh $$A_1$$ hoặc $$A_{n-1}$$ cũng bằng $$a$$. Lại lý luận tương tự, ta nhận được ba số liên tiếp đều bằng $$a$$ và như vậy phải có $$a = \lvert a - a \rvert = 0$$. Điều này dẫn đến tất cả các số đều bằng $$0$$ và mâu thuẫn với điều kiện (2).

![Hình bài OC23](/public/pi/tap7-so01-02/figures/fig30-oc23-da-giac-n.svg)

Với $$n = 3k$$, dễ dàng thấy rằng lần lượt viết các số $$0, \frac{1}{2k}, \frac{1}{2k}, 0, \frac{1}{2k}, \frac{1}{2k}, \dots$$ theo chiều kim đồng hồ lên các đỉnh sẽ thỏa mãn hai điều kiện trong đầu bài. Như vậy có thể thực hiện được khi và chỉ khi $$n$$ chia hết cho $$3$$. Hình vẽ trên minh họa cho trường hợp $$n = 6$$.

**OC24.** Có một bộ $$8$$ quân cờ domino như trong hình vẽ bên dưới, mỗi quân gồm hai ô vuông đơn vị:

![Bộ 8 quân domino OC24](/public/pi/tap7-so01-02/figures/fig31-oc24-domino.svg)

Liệu có thể lát kín hoàn toàn một bảng vuông có kích thước $$4 \times 4$$ bằng những quân domino này sao cho tổng số chấm trên mỗi hàng, mỗi cột đều bằng nhau?

*Lời giải.* Có thể lát thỏa mãn điều kiện đầu bài như sau (để đơn giản ta viết số thay cho các chấm trên domino):

| 1 | 2 | 8 | 9 |
|:---:|:---:|:---:|:---:|
| 4 | 5 | 5 | 6 |
| 8 | 7 | 3 | 2 |
| 7 | 6 | 4 | 3 |

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic Toán học Trẻ của Vương quốc Anh năm học 2022. Các bài toán này phù hợp với trình độ học sinh lớp 6–8.

**OC31.** Bốn góc trong một tứ giác có số đo là các số tự nhiên có $$2$$ chữ số $$\overline{ab}, \overline{cd}, \overline{bd}, \overline{ac}$$ như trong hình vẽ. Tìm tất cả các khả năng có thể của tập hợp bốn góc trên.

![Hình bài OC31](/public/pi/tap7-so01-02/figures/fig32-oc31-tu-giac.svg)

**OC32.** Cho hình ngũ giác đều $$ABCDE$$. Vẽ hai đường tròn: một có tâm $$A$$ và bán kính $$AB$$, và hình kia có tâm $$B$$ và bán kính $$BA$$. Gọi $$X$$ là giao điểm bên trong ngũ giác của hai đường tròn. Hỏi số đo của $$\angle DEX$$ bằng bao nhiêu?

**OC33.** Seth làm $$n$$ viên xúc xắc giống hệt nhau bằng cách gấp $$n$$ bản giống như trong hình bên. Sau đó, anh ta xếp lần lượt các viên xúc xắc chồng lên nhau thành một hình tháp thẳng đứng. Biết rằng tổng số chấm ở mỗi một trong bốn mặt xung quanh của tháp xúc xắc đều là số lẻ. Hỏi các giá trị có thể của $$n$$ là bao nhiêu?

![Hình bài OC33](/public/pi/tap7-so01-02/figures/fig33-oc33-xuc-xac.svg)
