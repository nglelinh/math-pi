---
layout: pi_article
issue_slug: "tap2-so07"
volume: 2
issue: 7
year: 2018
slug: "01-rong-hep-nho-to-deu-vay-ca"
section: "Toán học từ cổ điển đến hiện đại"
title: "Rộng hẹp nhỏ to đều vậy cả (hay Tôpô học là gì?)"
author: "Nguyễn Hữu Việt Hưng"
pages: "3–7"
lang: vi
permalink: /pi/tap2-so07/01-rong-hep-nho-to-deu-vay-ca/
---

Có những vấn đề của hình học không phụ thuộc vào kích cỡ to nhỏ, rộng hẹp hay dài ngắn của các đối tượng liên quan, mà chỉ phụ thuộc vào hình dáng và vị trí tương đối của chúng. Lĩnh vực nghiên cứu những tính chất bền vững dưới các phép biến đổi liên tục ("co dãn cao su") đó được gọi là **Tôpô học** (*Topology*). Leonhard Euler (1707–1783) được xem là người đặt nền móng cho ngành Tôpô học thông qua hai bài toán kinh điển dưới đây.

## 1. Bài toán về bảy chiếc cầu ở Königsberg

Thành phố cổ Königsberg (nay là Kaliningrad, Nga) có bảy chiếc cầu nối hai bờ sông Pregel với hai cù lao ở giữa. Năm 1735, Euler chứng minh rằng không thể tìm được một hành trình đi qua cả bảy chiếc cầu mỗi cầu đúng một lần mà không lặp lại, bởi khi mô hình hóa thành đồ thị gồm 4 đỉnh (hai bờ sông và hai cù lao) và 7 cạnh (bảy cây cầu), cả 4 đỉnh đều có bậc lẻ (lần lượt là 3, 3, 3 và 5), trong khi một hành trình Euler chỉ có tối đa 2 đỉnh bậc lẻ.

![Bảy chiếc cầu ở Königsberg và đồ thị Euler](/public/pi/tap2-so07/figures/konigsberg-bridges.svg)

## 2. Công thức đa diện Euler và đặc số Euler–Poincaré

Đối với mọi khối đa diện lồi có $$m$$ mặt, $$c$$ cạnh và $$d$$ đỉnh, Euler phát hiện bất biến nổi tiếng:

$$m - c + d = 2.$$

Nếu coi khối đa diện lồi làm bằng cao su và thổi phồng thành một mặt cầu, mọi mặt, cạnh, đỉnh trở thành các đa giác cong trên mặt cầu mà $$m - c + d = 2$$ vẫn không đổi. Mở rộng ra các mặt đóng khác nhau, ta thu được **đặc số Euler–Poincaré** $$\chi$$:

![Đặc số Euler-Poincaré trên mặt cầu, mặt xuyến và mặt xuyến kép](/public/pi/tap2-so07/figures/euler-characteristic-surfaces.svg)

- **Mặt cầu:** $$\chi = m - c + d = 2.$$
- **Mặt xuyến (cái săm ô tô):** Cắt theo 2 đường kinh tuyến và vĩ tuyến ($$c = 2$$) giao nhau tại 1 điểm ($$d = 1$$) tạo thành 1 hình chữ nhật ($$m = 1$$), nên $$\chi = 1 - 2 + 1 = 0.$$
- **Mặt xuyến kép (2 lỗ):** Chia bởi $$c = 6$$ đường cắt và $$d = 2$$ đỉnh thành $$m = 2$$ hình chữ nhật cong, nên $$\chi = 2 - 6 + 2 = -2.$$

Vì đặc số Euler–Poincaré là bất biến tôpô (không đổi dưới các phép biến đổi liên tục không xé rách hay dán dính), mặt cầu, mặt xuyến và mặt xuyến kép không cùng kiểu tôpô. Quả bóng đá làm từ 12 ngũ giác đều và 20 lục giác đều chính là một phân chia mặt cầu (với $$m = 32$$, $$c = 90$$, $$d = 60$$, $$32 - 90 + 60 = 2$$).
