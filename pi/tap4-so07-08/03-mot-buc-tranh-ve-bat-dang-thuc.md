---
layout: pi_article
issue_slug: "tap4-so07-08"
volume: 4
issue: "7-8"
year: 2020
slug: "mot-buc-tranh-ve-bat-dang-thuc"
section: "Quán Toán"
title: "Một “bức tranh” về bất đẳng thức"
author: "Nguyễn Tuấn Anh"
pages: "12–13"
lang: vi
permalink: /pi/tap4-so07-08/mot-buc-tranh-ve-bat-dang-thuc/
---

*GV, THPT chuyên Nguyễn Quang Diêu, Đồng Tháp.*

## Giới thiệu

Một bất đẳng thức (BĐT) có thể sử dụng để chứng minh một BĐT khác thì được xem là chặt hơn, mạnh hơn (ở đây chỉ xét cách sử dụng trực tiếp, không hỗ trợ bởi các BĐT phụ hay kỹ thuật khác). Cái khó của việc so sánh là không có một chuẩn mực hay phương pháp cụ thể nào; nếu một hướng tiếp cận chưa chứng minh được $$A \Rightarrow B$$ thì cũng chưa thể khẳng định $$A$$ không mạnh hơn $$B$$.

Trong bài viết này, tác giả “vẽ” ra một bức tranh so sánh một lớp các BĐT tách biến với giả thiết tích ba biến dương $$abc = 1$$. Ý tưởng được đúc kết từ cách ứng dụng bổ đề trong chứng minh BĐT (số báo 497 *Toán học và Tuổi trẻ* năm 2017). Một số bước so sánh chỉ cần biến đổi đại số, số khác sử dụng đạo hàm khảo sát hàm số hoặc hỗ trợ tách nhân tử bằng máy tính.

![Bức tranh so sánh một lớp các bất đẳng thức tách biến với abc = 1](/public/pi/tap4-so07-08/figures/fig03_inequality_map.svg)

*Giả thiết chung:* $$a, b, c$$ là các số thực dương có tích $$abc = 1$$.

## Các bất đẳng thức so sánh (01–33)

1. $$\frac{3\sqrt{a}}{\sqrt{a} + \sqrt{a + 3}} \ge \sqrt{a^2 + 3a} - a$$ *(T. Q. Anh)*
2. $$\frac{1}{a^2 + a + 1} + \frac{2}{3}\bigl(\sqrt{a^4 + 3a^2} - a^2\bigr) \ge 1$$ *(Vasile Cîrtoaje)*
3. $$\sqrt{16a^2 + 9} - 4a \ge \frac{3}{\sqrt{a^8} + \sqrt{a^4} + 1}$$ *(MEMO 2012)*
4. $$\frac{1}{\sqrt{2a^2 + 6a + 1}} \ge \frac{1}{\sqrt[3]{a^{10}} + \sqrt[3]{a^5} + 1}$$ *(N. V. Thạch)*
5. $$\frac{a + 3}{(a + 1)^2} \ge \frac{3}{\sqrt{a^8} + \sqrt[4]{a^8} + 1}$$ *(UK TST 2005)*
6. $$\frac{1}{2} - \frac{1}{2 + a} \ge \frac{1}{2\bigl(\sqrt[3]{a^{-4}} + \sqrt[3]{a^{-2}} + 1\bigr)}$$ *(Đắk Lắk 2016)*
7. $$\sqrt{a^2 - a + 1} - a + \frac{1}{2} \ge \frac{3}{2(a^2 + a + 1)}$$ *(Olympic 30/04/2018)*
8. $$\sqrt{16a^2 + 9} - 4a + 6\sqrt{\frac{1}{4 + 5\sqrt[3]{a^{-16}}}} \ge 3$$
9. $$\frac{1}{\sqrt{2a^2 + 6a + 1}} + 2\sqrt{\frac{1}{4 + 5a^{-1}}} \ge 1$$
10. $$\frac{a + 3}{(a + 1)^2} + 6\sqrt{\frac{1}{4 + 5\sqrt[3]{a^{-27}}}} \ge 3$$
11. $$-\frac{1}{a + 2} + \sqrt{\frac{1}{4 + 5\sqrt[3]{a^6}}} \ge 0$$
12. $$\sqrt{a^2 - a + 1} - a + 3\sqrt{\frac{1}{4 + 5\sqrt{a^{-9}}}} \ge 1$$
13. $$-\frac{a(a + 2)}{(a + 1)^2} + \frac{17}{16} \ge \frac{5}{16}\bigl(\sqrt{16a^2 + 9} - 4a\bigr)$$ *(Olympic KHTN 2016 (Extended))*
14. $$\sqrt{\frac{a}{a + 8}} \ge \frac{1}{3}\bigl(\sqrt{16a^{-11} + 9} - 4\sqrt{a^{-7}}\bigr)$$ *(IMO 2001)*
15. $$\frac{21}{20} - \frac{a(a + 2)}{(a + 1)^2} \ge \frac{9}{10\sqrt{2a^2 + 6a + 1}}$$
16. $$\frac{13}{12} - \frac{a(a + 2)}{(a + 1)^2} \ge \frac{a + 3}{3(a + 1)^2}$$
17. $$\sqrt{\frac{a}{a + 8}} \ge \frac{1}{\sqrt{2\sqrt{a^{-8}} + 6\sqrt{a^{-4}} + 1}}$$
18. $$\sqrt{\frac{a}{a + 8}} \ge \frac{\sqrt[12]{a^{-16}} + 3}{3\bigl(\sqrt[12]{a^{-16}} + 1\bigr)^2}$$
19. $$\frac{3}{4} - \frac{a(a + 2)}{(a + 1)^2} \ge \frac{3}{4}\bigl(\sqrt[3]{a^2} - \sqrt[3]{a} + 1 - \sqrt[3]{a^2}\bigr)$$
20. $$\sqrt{\frac{a}{a + 8}} + \frac{2}{\sqrt[3]{a^2} + 2} \ge 1$$
21. $$\sqrt{\frac{a}{a + 8}} - \frac{1}{3} \ge \frac{2}{3}\bigl(\sqrt[9]{a^{-8}} - \sqrt[9]{a^{-4}} + 1 - \sqrt[9]{a^{-4}}\bigr), \quad a \ge \frac{1}{200}$$
22. $$1 - \sqrt{\frac{2}{a + 1}} \ge \sqrt{a^{-4}} - \sqrt{a^{-2}} + 1 - \sqrt{a^{-2}}$$ *(Vasile Cîrtoaje)*
23. $$\frac{1}{2} - \sqrt{\frac{3(a^2 + a)}{2(a^2 + a + 1)}} + \frac{2a(a + 2)}{3(a + 1)^2} \ge 0$$ *(Nghệ An 2011)*
24. $$\frac{11}{8} - \sqrt{\frac{3(a^2 + a)}{2(a^2 + a + 1)}} \ge \frac{9}{8}\sqrt{\frac{a^{-1}}{a^{-1} + 8}}$$
25. $$-\frac{1}{a^2 - a + 1} + \sqrt{\frac{2}{a^4 + 1}} \ge 0$$ *(V. D. Quý)*
26. $$\sqrt{\frac{3(a^{-2} + \sqrt{a^{-2}})}{2(a^{-1} + \sqrt{a^{-1}} + 1)}} \ge \sqrt{\frac{1}{a^2 - a + 1}}$$ *(AMM 2016)*
27. $$\frac{1}{\sqrt{a} - \sqrt[4]{a} + 1} \ge \sqrt[4]{\frac{1}{a^2 - a + 1}}$$
28. $$a + 12\sqrt{\frac{3(a^{-1} + \sqrt{a^{-1}})}{2(a^{-1} + \sqrt{a^{-1}} + 1)}} \ge 13$$
29. $$\frac{1}{(a + 1)^3} + \frac{7}{8}\sqrt{\frac{3(\sqrt{a^{10}} + \sqrt{a^5})}{2(\sqrt{a^{10}} + \sqrt{a^5} + 1)}} \ge 1$$ *(VN TST 2005)*
30. $$\frac{a + 1}{a(a + 2)} + 1 \ge \frac{5}{3}\sqrt[3]{a^{-1}}$$ *(Bosnia and Herzegovina TST 2016)*
31. $$\frac{13}{24} - \frac{a^3}{a^8 + 1} \ge \frac{1}{3(a^{-8} + 1)^3}$$
32. $$\frac{1}{a + 2} - \frac{a}{a^2 + a + 1} + \frac{1}{2}\sqrt{\frac{1}{\sqrt[9]{a^{-16}} - \sqrt[9]{a^{-8}} + 1}} \ge \frac{1}{2}$$ *(Mihály Bencze – Crux Mathematicorum)*
33. $$\frac{1}{2} - \frac{a^3}{a^8 + 1} \ge \frac{9}{10}\left(\frac{1}{a^{-5} + 2} - \frac{a^{-5}}{a^{-10} + a^{-5} + 1}\right)$$
