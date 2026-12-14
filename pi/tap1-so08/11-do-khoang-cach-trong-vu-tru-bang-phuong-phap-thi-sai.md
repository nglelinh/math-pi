---
layout: pi_article
issue_slug: "tap1-so08"
volume: 1
issue: 8
year: 2017
slug: "do-khoang-cach-trong-vu-tru-bang-phuong-phap-thi-sai"
section: "Trạm thiên văn"
title: "Đo khoảng cách trong vũ trụ bằng phương pháp thị sai"
author: "Phạm Vũ Lộc"
pages: "47-49"
lang: vi
permalink: /pi/tap1-so08/do-khoang-cach-trong-vu-tru-bang-phuong-phap-thi-sai/
---

Trong thiên văn học, khoảng cách giữa các thiên thể lớn hơn rất nhiều so với kích thước trên Trái Đất, nên người ta sử dụng các phương pháp đo đạc đặc thù, phổ biến nhất là phương pháp *thị sai* — dựa trên sự sai khác vị trí biểu kiến của thiên thể trên nền bầu trời sao khi quan sát từ hai vị trí khác nhau (do Trái Đất tự quay trong ngày, quay quanh Mặt Trời trong năm, hoặc từ hai đài quan sát trên mặt đất).

## Thị sai ngày và thị sai chân trời

Góc tạo bởi hướng nhìn thiên thể từ nơi quan sát và hướng nhìn từ tâm Trái Đất $$G$$ (địa tâm) gọi là *thị sai ngày* ($$p$$). Khi thiên thể ở thiên đỉnh thì $$p = 0$$; khi thiên thể ở chân trời thì $$p$$ đạt cực đại và gọi là *thị sai chân trời* ($$p_0$$).

![Thị sai ngày và thị sai chân trời](/public/pi/tap1-so08/figures/thi-sai-ngay-1.svg)

Áp dụng định lý sin cho tam giác $$GSO$$ và $$GSO'$$ (với $$Z'$$ là khoảng cách thiên đỉnh — góc tới thiên đỉnh đo tại nơi quan sát):

$$\frac{\sin p}{R} = \frac{\sin(180^\circ - Z')}{d} = \frac{\sin Z'}{d}, \qquad \frac{\sin p_0}{R} = \frac{\sin 90^\circ}{d},$$

suy ra

$$\frac{\sin p}{\sin Z'} = \frac{R}{d} = \sin p_0 \implies \sin p = \sin p_0 \cdot \sin Z'. \qquad (1)$$

Khi góc thị sai rất nhỏ, ta có gần đúng

$$p = p_0 \cdot Z' \quad (\text{hay } p_0 \cdot \sin Z'). \qquad (2)$$

Để xác định thị sai chân trời $$p_0$$, xét hai vị trí $$O_1$$ và $$O_2$$ có cùng kinh độ và vĩ độ lần lượt là $$\varphi_1, \varphi_2$$ (dương ở Bắc bán cầu, âm ở Nam bán cầu), cùng đo khoảng cách thiên đỉnh $$Z'_1, Z'_2$$ của thiên thể $$S$$ khi qua trung thiên.

![Đo thị sai chân trời từ hai vị trí O1 và O2](/public/pi/tap1-so08/figures/thi-sai-ngay-2.svg)

Trong tứ giác $$GO_1SO_2$$:

$$(p_1 + p_2) + (180^\circ - Z'_1) + (180^\circ - Z'_2) + (\varphi_1 - \varphi_2) = 360^\circ \implies p_1 + p_2 = Z'_1 + Z'_2 - \varphi_1 + \varphi_2.$$

Kết hợp với $$p_1 = p_0 \sin Z'_1$$ và $$p_2 = p_0 \sin Z'_2$$, ta thu được

$$p_0 = \frac{Z'_1 + Z'_2 - \varphi_1 + \varphi_2}{\sin Z'_1 + \sin Z'_2},$$

từ đó tính được khoảng cách địa tâm $$d$$ theo $$(1)$$. Phương pháp thị sai ngày áp dụng cho các thiên thể gần trong Hệ Mặt Trời (ví dụ Mặt Trăng có thị sai chân trời $$57'2''67$$ và khoảng cách $$384\,400\text{ km}$$).

## Đo đơn vị thiên văn (AU)

Khoảng cách trung bình Trái Đất – Mặt Trời gọi là một đơn vị thiên văn (AU). Vì thị sai trực tiếp của Mặt Trời quá nhỏ dễ gây sai số lớn, năm 1672 Giovanni Cassini và Jean Richer đã đo gián tiếp qua thị sai của Sao Hỏa khi Trái Đất và Sao Hỏa giao hội (thẳng hàng về cùng một phía so với Mặt Trời):

![Đo khoảng cách tới Mặt Trời qua thị sai Sao Hỏa](/public/pi/tap1-so08/figures/thi-sai-sao-hoa.svg)

$$\sin p_M = \frac{R}{r_{\text{Đ}}}, \qquad \sin p_H = \frac{R}{r_H - r_{\text{Đ}}} \implies \frac{r_H}{r_{\text{Đ}}} - 1 = \frac{p_M}{p_H}.$$

Kết hợp tỉ số $$r_H / r_{\text{Đ}}$$ từ định luật III Kepler và phép đo thị sai Sao Hỏa từ Paris và Cayenne, họ tính được thị sai chân trời của Mặt Trời là $$9{,}5''$$. Sang thế kỷ XVIII, Edmund Halley (1716) đề xuất đo thị sai khi Sao Kim đi qua đĩa Mặt Trời (quan sát vào các năm 1761 và 1769), cho kết quả $$8{,}6''$$ (khá gần giá trị hiện đại $$8{,}79''$$).

![Đo thị sai Sao Kim khi đi qua Mặt Trời](/public/pi/tap1-so08/figures/thi-sai-sao-kim.svg)

## Thị sai năm và đơn vị parsec

Với các ngôi sao xa hơn, người ta dùng *thị sai năm* ($$\pi$$) — góc nhìn bán kính quỹ đạo Trái Đất quanh Mặt Trời:

$$d = \frac{1\text{ AU}}{\sin \pi}.$$

![Thị sai năm và đơn vị parsec](/public/pi/tap1-so08/figures/thi-sai-nam-parsec.svg)

Đơn vị *parsec* (pc) là khoảng cách tới thiên thể có thị sai năm bằng $$1''$$, tương đương khoảng $$3{,}26$$ năm ánh sáng (nas). Ngôi sao gần Hệ Mặt Trời nhất là Proxima Centauri (Cận tinh) có thị sai năm $$0{,}768''$$, tức cách khoảng $$1{,}302\text{ pc}$$ ($$4{,}246\text{ nas}$$). Phương pháp thị sai năm hiệu quả cho các thiên thể cách không quá $$100\text{ pc}$$; ở khoảng cách lớn hơn, thiên văn học hiện đại dùng thêm sao biến quang Cepheid, sao khổng lồ, cụm sao cầu, vùng H II, siêu tân tinh, hiệu ứng Doppler và định luật Hubble.
