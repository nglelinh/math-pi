---
layout: pi_article
issue_slug: "tap3-so11"
volume: 3
issue: 11
year: 2019
slug: "day-truy-hoi-tuyen-tinh-cap-mot"
section: "Học cùng Pi"
title: "Dãy truy hồi tuyến tính cấp một (Mô hình toán học đơn giản của nhiều bài toán thực tế)"
author: "Lê Đại Hải, Mai Công Mãn, Tạ Duy Phượng"
pages: "28–32"
lang: vi
permalink: /pi/tap3-so11/day-truy-hoi-tuyen-tinh-cap-mot/
---

Bài viết trình bày các bài toán thực tế dẫn đến mô hình toán học là dãy truy hồi tuyến tính cấp một và ứng dụng của nó trong giải toán cũng như thực tiễn.

---

## 1. Từ các bài toán thực tế

### 1.1. Sử dụng tài nguyên thiên nhiên
**Ví dụ 1.1.1.** *(Thi HSG Giải toán trên máy tính, Sở GD&ĐT Hà Nội, THCS, 2017)* Dự báo với mức độ tiêu thụ dầu không đổi như hiện nay, trữ lượng dầu sẽ hết sau $$100$$ năm. Thay vì không đổi, mức tiêu thụ dầu năm sau tăng lên $$5\%$$ so với năm trước. Hỏi sau bao nhiêu năm trữ lượng dầu sẽ hết?

**Lời giải.** Gọi mức tiêu thụ hiện nay là $$A$$ đơn vị, trữ lượng dầu là $$100A$$. Lượng dầu tiêu thụ năm thứ $$n$$ là $$x_n = 1{,}05^{n-1} A$$. Tổng lượng dầu tiêu thụ sau $$n$$ năm là:

$$S_n = A(1 + 1{,}05 + \dots + 1{,}05^{n-1}) = A \cdot \frac{1{,}05^n - 1}{0{,}05}.$$

Đặt $$S_n = 100A$$ ta được $$1{,}05^n = 6$$, suy ra:

$$n = \frac{\ln 6}{\ln 1{,}05} \approx 36{,}72 \approx 37 \text{ (năm)}.$$

Như vậy, thời gian cạn kiệt rút ngắn gần ba lần so với mức tiêu thụ hằng số.

### 1.2. Lạm phát
Với tỉ lệ lạm phát $$r\%/\text{năm}$$, giá của một vật có giá trị ban đầu $$x_0$$ sau $$n$$ năm là:

$$x_n = (1 + r\%)^n x_0.$$

Chẳng hạn, với $$r = 3\%$$, một vật giá \\$1000 sau $$20$$ năm có giá $$(1{,}03)^{20} \times 1000 \approx \$1806{,}11$$. Để giá trị đồng tiền giảm còn một nửa ($$x_n = 2x_0$$), cần $$n = \frac{\ln 2}{\ln 1{,}03} \approx 23{,}44$$ (khoảng $$24$$ năm).

### 1.3. Phân rã chất phóng xạ
Nếu tỉ lệ phân rã mỗi năm là $$r$$ ($$0 < r < 1$$) và chu kì bán rã là $$H$$, ta có:

$$x_n = (1 - r)^n x_0 = \left(\frac{1}{2}\right)^{\frac{n}{H}} x_0.$$

**Ví dụ 1.3.1.** Với carbon-14 có chu kì bán rã $$H \approx 5730$$ năm, mẫu xương còn $$54\%$$ lượng carbon-14 ban đầu có niên đại:

$$0{,}54 = \left(\frac{1}{2}\right)^{\frac{n}{5730}} \implies n = 5730 \times \frac{\ln(0{,}54)}{-\ln 2} \approx 5094 \text{ (năm)}.$$

### 1.4. Bài toán tăng trưởng dân số
Dân số hiện nay là $$x_0$$, tỉ lệ tăng dân số hằng năm là $$r\%$$, thì dân số sau $$n$$ năm là:

$$x_n = (1 + r\%)^n x_0. \qquad (1)$$

Biết 3 trong 4 đại lượng $$(n, r, x_0, x_n)$$, ta dễ dàng tìm đại lượng còn lại:

$$r\% = \sqrt[n]{\frac{x_n}{x_0}} - 1, \qquad n = \frac{\ln x_n - \ln x_0}{\ln(1 + r\%)}, \qquad x_0 = \frac{x_n}{(1 + r\%)^n}.$$

**Ví dụ 1.4.1.** *(Thi HSG Giải toán trên máy tính, Thừa Thiên-Huế, THCS, 2006–2007)* Dân số thành phố năm 2007 là $$330\,000$$ người.
- *Câu 1:* Với tỉ lệ tăng $$1{,}5\%/\text{năm}$$, số trẻ sinh năm 2001 (vào lớp 1 năm học 2007–2008) ước tính khoảng:

$$\frac{330\,000}{(1 + 0{,}015)^7} \times \frac{1{,}5}{100} \approx 4460 \text{ (em)}.$$

- *Câu 2:* Để đến năm học 2015–2016 chỉ cần $$120$$ phòng học lớp 1 (mỗi phòng $$35$$ em), tỉ lệ tăng dân số $$x\%$$ từ năm 2007 phải thỏa mãn:

$$330\,000\left(1 + \frac{x}{100}\right)\frac{x}{100} = 120 \times 35 \implies x \approx 1{,}25\%.$$

### 1.5. Bài toán lãi suất tiết kiệm (Lãi kép)
**Ví dụ 1.5.1.** *(Thi THPT Quốc gia 2018)* Gửi tiết kiệm với lãi suất $$7{,}5\%/\text{năm}$$ theo hình thức lãi kép. Để số tiền cả gốc lẫn lãi ít nhất gấp đôi ban đầu cần:

$$n \ge \frac{\ln 2}{\ln 1{,}075} \approx 9{,}58 \implies 10 \text{ (năm)}.$$

**Bài tập tự luyện:**
1. Tương tự Ví dụ 1.5.1 với $$r = 7{,}2\%$$, $$r = 6{,}6\%$$, $$r = 6{,}1\%$$. *(Đáp số: 10 năm; 11 năm; 12 năm.)*
2. *(THPT QG 2017)* Gửi 50 triệu đồng với lãi suất $$6\%/\text{năm}$$. Hỏi sau ít nhất bao nhiêu năm nhận được hơn 100 triệu đồng? *(Đáp số: 12 năm.)*
3. *(THPT QG 2017)* Năm 2016 trả lương 1 tỷ đồng, mỗi năm tăng $$15\%$$. Năm nào tổng tiền lương lần đầu vượt quá 2 tỷ đồng? *(Đáp số: năm thứ 6, tức năm 2021.)*
4. *(Thừa Thiên-Huế, 2008–2009)* Bạn Châu gửi 5 triệu đồng lần lượt qua ba giai đoạn lãi suất $$0{,}7\%/\text{tháng}$$ (chưa đầy 1 năm), $$1{,}15\%/\text{tháng}$$ (6 tháng), $$0{,}9\%/\text{tháng}$$ (một số tháng tròn) và rút được $$5\,747\,478{,}359$$ đồng. Hỏi tổng số tháng bạn Châu đã gửi?

### 1.6. Cuộn giấy, cuộn vải
Cuộn giấy có lõi đường kính $$d_0$$ và bề dày giấy là $$t$$. Khi quấn $$n$$ vòng, đường kính ngoài là $$d_n = d_0 + 2tn$$, nên tổng chiều dài cuộn giấy $$x_n$$ thỏa mãn dãy truy hồi cấp một không thuần nhất:

$$x_{n+1} = x_n + \pi(d_0 + 2tn), \quad x_0 = 0.$$

*(Còn nữa)*
