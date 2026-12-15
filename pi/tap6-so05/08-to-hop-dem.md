---
layout: pi_article
issue_slug: "tap6-so05"
volume: 6
issue: "5"
year: 2022
slug: "to-hop-dem"
section: "Diễn đàn Dạy và Học Toán"
title: "Tổ hợp đếm"
author: "Vũ Hải Sơn"
pages: "41–44"
lang: vi
permalink: /pi/tap6-so05/to-hop-dem/
---

*Lời tòa soạn: Tạp chí Pi xin giới thiệu tới bạn đọc bài viết về chủ đề Tổ hợp đếm dành cho học sinh chương trình giáo dục phổ thông mới môn Toán, đạt giải Nhì kỳ thi "Bài giảng và bài viết về Toán học" mang tên Hoàng Tụy.*

## 1. Giới thiệu

Trong chương trình Toán phổ thông, tổ hợp đếm là mảng kiến thức quan trọng sử dụng quy tắc cộng, quy tắc nhân cùng các khái niệm hoán vị, chỉnh hợp, tổ hợp để xác định số lượng đối tượng có cùng tính chất một cách hiệu quả và chính xác.

## 2. Cách tư duy trong bài toán tổ hợp đếm

Điều đầu tiên khi giải bài toán đếm là hiểu rõ đối tượng cần đếm và các tính chất đặc trưng của nó, sau đó chia nhỏ thao tác đếm theo hai cách cơ bản:
- Chia tập đối tượng thành các nhóm rời nhau (dùng quy tắc cộng).
- Chia quá trình tạo đối tượng thành các công đoạn liên tiếp (dùng quy tắc nhân).

**Ví dụ 2.1.** Tìm số các số tự nhiên có $$4$$ chữ số và chia hết cho $$5$$.
- *Cách 1 (quy tắc cộng)*: chia thành hai nhóm tận cùng bằng $$0$$ và tận cùng bằng $$5$$.
- *Cách 2 (quy tắc nhân)*: chọn lần lượt bốn chữ số $$a, b, c, d$$ với $$a \in \{1,\dots,9\}$$ và $$d \in \{0, 5\}$$.

**Ví dụ 2.2 (Hoán vị vòng quanh).** Có một bàn tròn gồm $$n$$ chỗ ngồi giống hệt nhau và $$n$$ người. Số cách xếp khác nhau là:

$$Q_n = \frac{n!}{n} = (n - 1)!$$

*(Sai lầm thường gặp là đếm thành $$n!$$ do quên rằng việc xoay vòng các ghế không tạo ra cách xếp mới.)*

**Ví dụ 2.3 (Nguyên lý bù trừ đơn giản).** Xếp $$5$$ người $$A, B, C, D, E$$ thành một hàng ngang:
- Số cách xếp sao cho $$A$$ và $$B$$ đứng cạnh nhau: coi $$(A, B)$$ là một nhóm, có $$2! \cdot 4! = 48$$ cách.
- Số cách xếp sao cho $$C$$ và $$D$$ không đứng cạnh nhau: $$5! - 48 = 120 - 48 = 72$$ cách.

**Ví dụ 2.4 (Sắp xếp thứ tự công đoạn hợp lý).** Chọn từ $$5$$ học sinh $$A, B, C, D, E$$ ra $$1$$ lớp trưởng, $$1$$ bí thư, $$1$$ thủ quỹ và $$2$$ lớp phó thỏa mãn: (1) $$A$$ không làm bí thư; (2) thủ quỹ là $$B$$ hoặc $$C$$; (3) lớp trưởng là $$D$$ hoặc $$E$$.
Ta chọn các vị trí bị ràng buộc trước: chọn thủ quỹ ($$2$$ cách), chọn lớp trưởng ($$2$$ cách), chọn bí thư ($$2$$ cách, trừ lớp trưởng, thủ quỹ và $$A$$), chọn hai lớp phó ($$1$$ cách). Tổng cộng có $$2 \cdot 2 \cdot 2 \cdot 1 = 8$$ cách.

## 3. Lập sơ đồ hình cây trong bài toán đếm

Sơ đồ hình cây giúp trực quan hóa các công đoạn và sự phân nhánh khi các bước có ràng buộc lẫn nhau:

- **Ví dụ 3.1.** Số các số tự nhiên có $$3$$ chữ số khác nhau và chia hết cho $$5$$:
  - Tận cùng $$c = 0$$: có $$A_9^2 = 72$$ số.
  - Tận cùng $$c = 5$$: có $$8 \cdot 8 = 64$$ số.
  - Tổng cộng: $$72 + 64 = 136$$ số.
- **Ví dụ 3.2.** Đếm số tự nhiên chẵn gồm $$4$$ chữ số khác nhau nhỏ hơn $$2172$$: xét cây phân nhánh theo chữ số hàng nghìn $$a \in \{1, 2\}$$, thu được $$280 + 21 + 5 + 8 + 5 = 319$$ số.

## 4. Bài tập tự luyện

1. Có bao nhiêu số tự nhiên có $$5$$ chữ số khác nhau mà trong biểu diễn thập phân không có các chữ số $$2, 4, 6, 7$$?
2. Có $$5$$ bác sĩ nam, $$3$$ y tá nữ và $$4$$ y tá nam. Có bao nhiêu cách lập một đoàn công tác gồm $$3$$ người sao cho có cả nam và nữ?
3. Có bao nhiêu số tự nhiên có $$10$$ chữ số khác nhau sao cho không có ba chữ số lẻ liên tiếp?
4. Đề cử $$5$$ người $$A, B, C, D, E$$ vào các chức vụ ($$1$$ tổng giám đốc, $$2$$ phó tổng giám đốc, $$1$$ giám đốc kinh doanh, $$1$$ giám đốc marketing) với điều kiện $$E$$ không làm tổng giám đốc; $$A$$ hoặc $$C$$ làm phó tổng giám đốc; $$A$$ hoặc $$C$$ làm giám đốc marketing. Hỏi có bao nhiêu phương án nhân sự?
5. Bài toán mất thứ tự (derangement): $$n$$ nhà toán học viết thư cho nhau rồi bỏ ngẫu nhiên vào $$n$$ phong bì sao cho mỗi người nhận một bức thư. Có bao nhiêu cách để không có bức thư nào gửi đúng địa chỉ? Mở rộng cho trường hợp có đúng $$k$$ bức thư gửi đúng địa chỉ.
6. Có $$n$$ khách du lịch và $$k$$ khách sạn ($$k \le n$$). Có bao nhiêu cách xếp khách vào $$k$$ khách sạn sao cho mỗi khách sạn có ít nhất $$1$$ người?
7. Dùng suy luận tổ hợp, chứng minh rằng với mọi số nguyên dương $$n$$ và $$k$$ ($$2 \le k \le n - 2$$):

$$C_n^k = C_{n-2}^k + 2 C_{n-2}^{k-1} + C_{n-2}^{k-2}.$$

---

### Tài liệu tham khảo

1. Đoàn Quỳnh (Chủ biên), Trần Nam Dũng, Nguyễn Vũ Lương, Đặng Hùng Thắng, *Tài liệu chuyên toán Đại số và Giải tích 11*, NXB Giáo dục Việt Nam, 2018.
2. Phạm Minh Phương, *Một số chuyên đề tổ hợp bồi dưỡng học sinh giỏi Trung học phổ thông*, NXB Giáo dục Việt Nam, 2010.
3. Stasys Jukna, *Extremal Combinatorics*, Springer, 2001.
