---
layout: pi_article
issue_slug: "tap2-so04"
volume: 2
issue: 4
year: 2018
slug: "trang-xanh-va-sieu-trang"
section: "Trạm Thiên văn"
title: "Trăng xanh và siêu trăng"
author: "Phạm Vũ Lộc"
pages: "39-40"
lang: vi
permalink: /pi/tap2-so04/trang-xanh-va-sieu-trang/
---

Nguyệt thực ngày 31/01/2018 vừa qua là một lần nguyệt thực toàn phần đặc biệt, theo ngôn ngữ báo chí thì nó xảy ra đồng thời với hiện tượng “trăng xanh” và “siêu trăng”.

## Trăng xanh

*Trăng xanh* vốn là hiện tượng một mùa nhất định có tới 4 lần trăng tròn (thay vì thường chỉ có 3), tương tự nguyên nhân của tháng nhuận âm lịch: mỗi năm chí tuyến có

$$\frac{365{,}2422 \text{ ngày}}{29{,}5306 \text{ ngày}} = 12{,}3683 \text{ tuần trăng}$$

nên sau khoảng $$\frac{1}{0{,}3683} = 2{,}7152$$ năm lại có thêm tuần trăng thứ 13 trong năm đó, và lần trăng tròn thứ ba trong 4 lần của mùa ấy gọi là trăng xanh. Ngày nay, truyền thông thường hiểu “trăng xanh” là lần trăng tròn thứ hai trong cùng một tháng dương lịch (vốn dài 30–31 ngày, trong khi tuần trăng dài 29,53 ngày).

Về nguồn gốc tên gọi, “trăng xanh” dịch từ tiếng Anh *blue moon*, trong đó *blue* bắt nguồn từ từ cổ *belewe* nghĩa là “phản bội” — chỉ tuần trăng nhuận khiến người xưa phải đợi thêm một tháng mới kết thúc mùa.

## Siêu trăng

*Siêu trăng* là khái niệm truyền thông chỉ hiện tượng trăng tròn ở gần điểm cận địa (điểm gần Trái Đất nhất) trên quỹ đạo elip. Khoảng cách tới điểm viễn địa xa nhất là $$r_{a\max} \approx 407.000 \text{ km}$$, còn tới điểm cận địa gần nhất là $$r_{p\min} \approx 357.000 \text{ km}$$. Tỉ số kích thước góc biểu kiến giữa hai vị trí là:

$$\frac{2\alpha_p}{2\alpha_a} \approx \frac{\tan \alpha_p}{\tan \alpha_a} = \frac{R_T / r_p}{R_T / r_a} = \frac{r_a}{r_p} = \frac{407.000}{357.000} \approx 114\%$$

với $$R_T$$ là bán kính Mặt Trăng, $$\alpha_p$$ và $$\alpha_a$$ là góc nhìn bán kính Mặt Trăng tại điểm cận địa và viễn địa. Diện tích biểu kiến (và độ sáng) khi đó lớn hơn khoảng $$114\%^2 \approx 130\%$$ (tức lớn hơn khoảng 30%). Tuy nhiên, hiệu ứng Mặt Trăng to khi gần chân trời chủ yếu do ảo giác so sánh với địa vật.

## Ngưỡng xác định siêu trăng

Theo tiêu chuẩn của Richard Nolle (1979), siêu trăng là trăng tròn nằm trong khoảng 90% (trở lên) quanh điểm cận địa trên quỹ đạo:

$$r \le r_0 = r_a - 90\%(r_a - r_p) = r_p + 10\%(r_a - r_p)$$

Với giá trị trung bình của $$r_a$$ và $$r_p$$, ta có $$r_0 = 367.607 \text{ km}$$.

Xét phương trình elip của quỹ đạo Mặt Trăng trong tọa độ cực lấy gốc tại Trái Đất và hướng gốc về phía điểm cận địa (Hình 1):

![Hình 1: Quỹ đạo elip của Mặt Trăng quanh Trái Đất](/public/pi/tap2-so04/figures/trang-xanh-h1.svg)

$$r(\theta) = \frac{a(1 - e^2)}{1 + e\cos\theta}$$

với $$r$$ là khoảng cách Trái Đất – Mặt Trăng, $$a$$ là bán kính trục lớn, $$e$$ là độ lệch tâm, $$\theta$$ là ly giác tính từ điểm cận địa. Tại $$\theta = 0$$ và $$\theta = \pi$$, ta có $$r_p = a(1 - e)$$ và $$r_a = a(1 + e)$$. Thay vào điều kiện ngưỡng $$r_a - 0{,}9(r_a - r_p) = r_0(\theta_0)$$:

$$a(1 + e) - 0{,}9 \times 2ae = \frac{a(1 - e^2)}{1 + e\cos\theta_0}$$

$$1 + e\cos\theta_0 = \frac{1 - e^2}{1 - 0{,}8e} \implies \cos\theta_0 = \frac{e^2 - 0{,}8e}{e(1 - 0{,}8e)} = \frac{e - 0{,}8}{1 - 0{,}8e}$$

Với $$e$$ nằm trong khoảng $$0{,}026\text{–}0{,}077$$ (trung bình $$0{,}0549$$), ta thu được $$\theta_0 \in [37{,}77^\circ; 39{,}60^\circ]$$, tức là trăng tròn cách thời điểm cận địa không quá 3 ngày thì được gọi là siêu trăng.

Vì một tháng cận điểm dài 27,55455 ngày còn tuần trăng dài 29,53059 ngày, nên 14 tuần trăng ($$\approx 413$$ ngày 10 giờ 17 phút) xấp xỉ 15 tháng cận điểm ($$\approx 413$$ ngày 7 giờ 38 phút). Với ngưỡng 90% như trên, mỗi năm đều có ít nhất 4 lần siêu trăng.

Lần tiếp theo nguyệt thực đi cùng siêu trăng là ngày 21/1/2019; lần siêu trăng tròn lớn nhất thế kỷ sẽ diễn ra ngày 6/12/2052 ở khoảng cách chỉ 356.429 km, còn lần trăng tròn gần cận điểm nhất về thời gian diễn ra vào ngày 25/11/2034 (cách cận điểm chỉ khoảng 26 phút).
