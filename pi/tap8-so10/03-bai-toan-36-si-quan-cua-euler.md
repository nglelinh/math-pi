---
layout: pi_article
issue_slug: "tap8-so10"
section: "Toán của Bi"
title: "“Bài toán 36 sĩ quan” của Euler"
author: "Nguyễn Thanh Giang"
pages: "14–16"
lang: vi
permalink: /pi/tap8-so10/bai-toan-36-si-quan-cua-euler/
---

*Nguyễn Thanh Giang (Phó Hiệu trưởng Trường THPT Chuyên Hưng Yên)*

Khi học toán ở bậc học Tiểu học các bạn đã được làm quen với bài tập về điền số vào các ô của hình vuông sao cho tổng các số trong các ô ở mọi dòng, mọi cột và trên hai đường chéo là một số $$S$$ không đổi. Chẳng hạn hình vuông bậc $$3$$ (với $$3 \times 3$$ ô vuông), trong đó $$S = 15$$ (Hình 1).

| $$2$$ | $$9$$ | $$4$$ |
| :---: | :---: | :---: |
| $$7$$ | $$5$$ | $$3$$ |
| $$6$$ | $$1$$ | $$8$$ |

*Hình 1.*

Người ta đã biết về hình vuông này từ lâu và đặt cho nó cái tên là *ma phương bậc 3*. Ở thế kỷ XV, có nơi người ta vẽ một ma phương treo trong nhà hoặc đeo ở ngực vì nghĩ rằng ma quỷ, bệnh tật đều sợ ma phương! Trong Viện bảo tàng lịch sử Việt Nam có chiếc chóe gốm men do những người thợ gốm Bát Tràng chế ra trên đó có bảng vuông thể hiện các số bằng các chấm tròn. Điều kỳ diệu của bảng số này là: các số $$1, 2, 3, \dots, 8, 9$$ được sắp xếp thành ma phương bậc ba.

Có một loại hình vuông khác gần gũi với ma phương là *hình vuông latin*. Hình vuông latin bậc $$n$$ có $$n \times n$$ ô ($$n$$ dòng, $$n$$ cột), mỗi ô viết một số từ $$1$$ đến $$n$$, sao cho ở mỗi dòng, mỗi cột đều có đủ cả $$n$$ số, mỗi số xuất hiện đúng một lần. Hình 2 và Hình 3 là hai hình vuông latin bậc $$4$$ (mỗi dòng, mỗi cột có đủ bốn số từ $$1$$ đến $$4$$). Hình 3 cũng là một ma phương. Hai hình vuông latin này có tính chất đặc biệt đó là: Nếu chồng hình vuông này lên hình vuông kia thì ở mỗi ô ta có một cặp số (sắp thứ tự) và tất cả các cặp số đó đều khác nhau (Hình 4). Hai hình vuông latin như vậy gọi là *hai hình vuông latin trực giao*.

| $$1$$ | $$2$$ | $$3$$ | $$4$$ |
| :---: | :---: | :---: | :---: |
| $$2$$ | $$1$$ | $$4$$ | $$3$$ |
| $$3$$ | $$4$$ | $$1$$ | $$2$$ |
| $$4$$ | $$3$$ | $$2$$ | $$1$$ |

*Hình 2.*

| $$1$$ | $$2$$ | $$3$$ | $$4$$ |
| :---: | :---: | :---: | :---: |
| $$3$$ | $$4$$ | $$1$$ | $$2$$ |
| $$4$$ | $$3$$ | $$2$$ | $$1$$ |
| $$2$$ | $$1$$ | $$4$$ | $$3$$ |

*Hình 3.*

Bài toán tìm các hình vuông latin trực giao được nhà toán học Euler đặt ra đầu tiên, dưới dạng bài toán: *"Có 36 sĩ quan với 6 cấp bậc khác nhau và thuộc 6 binh chủng khác nhau (mỗi binh chủng có 6 sĩ quan với đúng 6 cấp bậc khác nhau). Hãy xếp các sĩ quan đó thành 6 hàng, sao cho ở bất kỳ hàng ngang hay hàng dọc nào cũng có các sĩ quan thuộc đủ các cấp bậc và đủ các binh chủng."*

| $$(1,1)$$ | $$(2,2)$$ | $$(3,3)$$ | $$(4,4)$$ |
| :---: | :---: | :---: | :---: |
| $$(2,3)$$ | $$(1,4)$$ | $$(4,1)$$ | $$(3,2)$$ |
| $$(3,4)$$ | $$(4,3)$$ | $$(1,2)$$ | $$(2,1)$$ |
| $$(4,2)$$ | $$(3,1)$$ | $$(2,4)$$ | $$(1,3)$$ |

*Hình 4.*

Đây chính là bài toán tìm các hình vuông latin trực giao. Euler không giải được bài toán này. Ông không tìm được cặp hình vuông latin trực giao bậc $$6$$. Nhưng ông đã chứng minh được rằng bài toán có lời giải với mọi $$n$$ lẻ và với $$n$$ chẵn là bội của $$4$$. Lúc bấy giờ ông dự đoán bài toán không có lời giải với $$n$$ có dạng $$4k + 2$$. Năm 1901 người ta chứng minh được bài toán không có lời giải với $$n = 6$$, tương ứng với $$k = 1$$, nghĩa là bài toán $$36$$ sĩ quan của Euler không giải được. Đến năm 1959, nhờ máy tính điện tử, người ta tìm được các hình vuông latin trực giao với $$n = 10$$, rồi $$n = 14, 18, 22$$, và sau đó đã chứng minh được rằng tồn tại những cặp hình vuông latin trực giao với mọi $$n$$ khác $$6$$. Lý thuyết về hình vuông latin trực giao có nhiều ứng dụng trong thống kê, lý thuyết thông tin,...

Cấp bậc quân hàm của sĩ quan trong Quân đội nhân dân Việt Nam hiện nay được quy định tại Luật Sĩ quan Quân đội nhân dân Việt Nam. Theo Điều 10, Điều 11 Luật Sĩ quan Quân đội nhân dân Việt Nam, cấp bậc quân hàm của sĩ quan gồm 3 cấp, 12 bậc:

- **Cấp tướng có bốn bậc:** Đại tướng; Thượng tướng, Đô đốc Hải quân; Trung tướng, Phó đô đốc Hải quân; Thiếu tướng, Chuẩn Đô đốc Hải quân.
- **Cấp tá có bốn bậc:** Đại tá; Thượng tá; Trung tá; Thiếu tá.
- **Cấp úy có bốn bậc:** Đại úy; Thượng úy; Trung úy; Thiếu úy.

Hình 4 cho ta lời giải của bài toán Euler trong trường hợp có $$16$$ sĩ quan với $$4$$ cấp bậc khác nhau thuộc $$4$$ binh chủng khác nhau. Chẳng hạn các sĩ quan có $$4$$ cấp bậc: Trung tá; Thiếu tá; Đại úy; Thượng úy; Các sĩ quan thuộc $$4$$ binh chủng: Pháo binh, Thông tin, Công binh, Đặc công. Ta gán cho mỗi bậc sĩ quan một số từ $$1$$ đến $$4$$, mỗi binh chủng một số cũng từ $$1$$ đến $$4$$: Trung tá – $$1$$, Thiếu tá – $$2$$, Đại úy – $$3$$, Thượng úy – $$4$$ và Pháo binh – $$1$$, Thông tin – $$2$$, Công binh – $$3$$, Đặc công – $$4$$. Hình 4 cho một lời giải của bài toán Euler, với $$(1,1)$$ là Trung tá pháo binh, $$(2,3)$$ là Thiếu tá công binh, $$(4,2)$$ là Thượng úy thông tin,... Hình 5 và Hình 6 là hai cách xếp khác.

| $$(2,1)$$ | $$(3,2)$$ | $$(4,3)$$ | $$(1,4)$$ |
| :---: | :---: | :---: | :---: |
| $$(3,4)$$ | $$(2,3)$$ | $$(1,2)$$ | $$(4,1)$$ |
| $$(1,3)$$ | $$(4,4)$$ | $$(2,1)$$ | $$(3,2)$$ |
| $$(4,2)$$ | $$(1,1)$$ | $$(3,4)$$ | $$(2,3)$$ |

*Hình 5.*

| $$(1,1)$$ | $$(2,4)$$ | $$(3,2)$$ | $$(4,3)$$ |
| :---: | :---: | :---: | :---: |
| $$(4,2)$$ | $$(3,3)$$ | $$(2,1)$$ | $$(1,4)$$ |
| $$(3,4)$$ | $$(4,1)$$ | $$(1,3)$$ | $$(2,2)$$ |
| $$(2,3)$$ | $$(1,2)$$ | $$(4,4)$$ | $$(3,1)$$ |

*Hình 6.*

Cuối cùng mời bạn đọc hãy tìm những hình vuông latin trực giao để giải quyết bài toán sau nhé:

> *Trong đợt dịch COVID có $$25$$ sĩ quan quân đội được điều động từ $$5$$ binh chủng Pháo binh, Tăng thiết giáp, Công binh, Thông tin, Hóa học; mỗi binh chủng $$5$$ sĩ quan với $$5$$ cấp bậc khác nhau Đại tá, Thượng tá, Đại úy, Trung úy, Thiếu úy để thành $$5$$ tổ công tác đến $$5$$ vùng có dịch chỉ huy các chiến sĩ tham gia công tác phòng chống dịch. Mỗi tổ công tác phải có đủ người của $$5$$ binh chủng khác nhau với $$5$$ cấp bậc khác nhau. Trong mỗi tổ công tác người có cấp bậc cao nhất có vai trò chỉ huy trưởng. Hãy lập $$5$$ tổ công tác phòng chống dịch?*

**Đáp án:**

Hình 7 và Hình 8 là hai hình vuông latin trực giao bậc $$5$$:

| $$1$$ | $$2$$ | $$3$$ | $$4$$ | $$5$$ |
| :---: | :---: | :---: | :---: | :---: |
| $$3$$ | $$4$$ | $$5$$ | $$1$$ | $$2$$ |
| $$5$$ | $$1$$ | $$2$$ | $$3$$ | $$4$$ |
| $$2$$ | $$3$$ | $$4$$ | $$5$$ | $$1$$ |
| $$4$$ | $$5$$ | $$1$$ | $$2$$ | $$3$$ |

*Hình 7.*

| $$5$$ | $$1$$ | $$2$$ | $$3$$ | $$4$$ |
| :---: | :---: | :---: | :---: | :---: |
| $$1$$ | $$2$$ | $$3$$ | $$4$$ | $$5$$ |
| $$4$$ | $$5$$ | $$1$$ | $$2$$ | $$3$$ |
| $$3$$ | $$4$$ | $$5$$ | $$1$$ | $$2$$ |
| $$2$$ | $$3$$ | $$4$$ | $$5$$ | $$1$$ |

*Hình 8.*

Ta gán cho mỗi bậc sĩ quan một số từ $$1$$ đến $$5$$, mỗi binh chủng một số cũng từ $$1$$ đến $$5$$: Đại tá – $$1$$, Thượng tá – $$2$$, Đại úy – $$3$$, Trung úy – $$4$$, Thiếu úy – $$5$$ và Pháo binh – $$1$$, Tăng thiết giáp – $$2$$, Công binh – $$3$$, Thông tin – $$4$$, Hóa học – $$5$$. Ta có cách lập các Tổ công tác là các thành viên của $$5$$ cột hoặc $$5$$ hàng trong Hình 9 sau đây:

| $$(1,5)$$ | $$(2,1)$$ | $$(3,2)$$ | $$(4,3)$$ | $$(5,4)$$ |
| :---: | :---: | :---: | :---: | :---: |
| $$(3,1)$$ | $$(4,2)$$ | $$(5,3)$$ | $$(1,4)$$ | $$(2,5)$$ |
| $$(5,4)$$ | $$(1,5)$$ | $$(2,1)$$ | $$(3,2)$$ | $$(4,3)$$ |
| $$(2,3)$$ | $$(3,4)$$ | $$(4,5)$$ | $$(5,1)$$ | $$(1,2)$$ |
| $$(4,2)$$ | $$(5,3)$$ | $$(1,4)$$ | $$(2,5)$$ | $$(3,1)$$ |

*Hình 9.*
