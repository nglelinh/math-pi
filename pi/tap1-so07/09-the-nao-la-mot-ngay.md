---
layout: pi_article
issue_slug: "tap1-so07"
volume: 1
issue: 7
year: 2017
slug: "09-the-nao-la-mot-ngay"
section: "Trạm Thiên văn"
title: "Thế nào là một ngày? (tiếp theo)"
author: "Phạm Vũ Lộc"
pages: "47–49"
lang: vi
permalink: /pi/tap1-so07/09-the-nao-la-mot-ngay/
---

## Giây SI, giờ nguyên tử và giây nhuận

Ngày mặt trời trung bình (NMTTB) được chia làm 24 giờ, mỗi ngày SI tiêu chuẩn dài $$86\,400\text{ giây}$$. Tuy nhiên, từ năm 1998, giây SI được định nghĩa độc lập bằng $$9\,192\,631\,770$$ chu kỳ bức xạ của nguyên tử $${}^{133}\text{Cs}$$. Do đó, **giờ nguyên tử quốc tế (TAI)** làm cơ sở cho **giờ phối hợp quốc tế (UTC)**, còn chuyển động tự quay thực tế của Trái Đất tại kinh tuyến gốc xác định **giờ quốc tế (UT1)** (được đo chính xác bằng giao thoa kế đường dài, đo laser tới Mặt Trăng và vệ tinh).

- Do lực hấp dẫn thủy triều của Mặt Trăng, tốc độ tự quay của Trái Đất chậm dần, làm NMTTB dài thêm khoảng $$2{,}3\,\text{ms}$$ mỗi thế kỷ (thời khủng long, một ngày chỉ dài khoảng 23 giờ). Bù lại, hiện tượng băng tan làm trọng tâm gần trục quay hơn khiến Trái Đất quay nhanh lên một chút, nên thực tế NMTTB dài thêm khoảng $$1{,}4\,\text{ms}$$ mỗi thế kỷ.
- Vào năm 1820, NMTTB dài đúng $$86\,400\text{ giây}$$, nhưng đến nay (2017) đã dài hơn khoảng $$2\,\text{ms}$$. Cứ sau khoảng:
  $$\frac{1\,\text{s}}{2\,\text{ms/ngày}} = 500\text{ ngày},$$
  giờ UT1 chậm hơn UTC khoảng $$1\text{ giây}$$. Để giữ $$\lvert \text{UTC} - \text{UT1} \rvert \le 0{,}9\text{ giây}$$, người ta thêm **1 giây nhuận** vào cuối ngày 30/6 hoặc 31/12 (khi đó ngày dân sự dài $$86\,401\text{ giây}$$). Từ năm 1972 đến 2017 đã có **27 giây nhuận** được công bố, và hiện tại UTC chậm hơn TAI **37 giây** (gồm 10 giây chênh lệch tích lũy từ 1958 đến 1972 cộng với 27 giây nhuận).

![Quan hệ giữa giờ nguyên tử quốc tế TAI, UTC, UT1 và giây nhuận](/public/pi/tap1-so07/figures/time-scales-tai-utc-ut1.svg)

## Múi giờ, Đường đổi ngày quốc tế và giờ mùa hè

Mặt Trời đi hết một vòng $$360^\circ$$ trong 24 giờ, nên hai kinh tuyến lệch nhau $$1^\circ$$ có giờ địa phương lệch nhau:
$$\frac{24\text{h} \times 60\text{ phút}}{360^\circ} = 4\text{ phút}.$$
Quy ước chia Trái Đất thành 24 múi giờ (mỗi múi rộng $$15^\circ$$ kinh tuyến), lấy kinh tuyến gốc $$0^\circ$$ đi qua đài thiên văn Greenwich (Anh) làm chuẩn (GMT). Vì lý do lịch sử – chính trị, nhiều quốc gia tự chọn múi giờ pháp định riêng:
- Trước năm 1967, cả hai miền Việt Nam dùng múi giờ GMT+8. Sau năm 1967, miền Bắc chuyển sang GMT+7 nên điểm sóc tháng Giêng Tết Mậu Thân 1968 rơi vào $$23\text{h}31$$ ngày 29/1/1968 theo giờ Hà Nội (GMT+7) nhưng là $$00\text{h}31$$ ngày 30/1/1968 theo giờ Sài Gòn (GMT+8).
- Tại kinh tuyến $$180^\circ$$, phía Đông là GMT-12 và phía Tây là GMT+12 (lệch nhau đúng 1 ngày). **Đường đổi ngày quốc tế** được vạch quanh kinh tuyến $$180^\circ$$ (uốn lượn để không cắt đôi lãnh thổ một quốc gia): đi từ Đông sang Tây đường này phải tăng 1 ngày, và ngược lại.
- Ở các nước vĩ độ cao, mùa hè áp dụng **giờ mùa hè** (vặn đồng hồ tăng thêm 1 giờ vào mùa xuân và trả lại vào mùa thu) để tiết kiệm năng lượng chiếu sáng và sưởi ấm.
