---
layout: pi_article
issue_slug: "tap4-so04"
volume: 4
issue: 4
year: 2020
slug: "dao-ham-phan-1"
section: "Học cùng Pi"
title: "Đạo hàm (Phần I)"
author: "Phùng Hồ Hải, Nguyễn Hiệp"
pages: "30–36"
lang: vi
permalink: /pi/tap4-so04/dao-ham-phan-1/
---

## 1. Bài toán tốc độ

### 1.1. Tốc độ trung bình

Tốc độ trung bình được xác định theo quy tắc quen thuộc:

$$\text{Tốc độ trung bình} = \frac{\text{Quãng đường đi được}}{\text{Thời gian}}.$$

Yếu tố quan trọng nhất trong các bài toán thực tế là xác định đơn vị phù hợp (chẳng hạn $$\text{km/h}$$ cho xe khách, $$\text{m/h}$$ cho con sên, $$\text{km/s}$$ cho tàu vũ trụ: tốc độ vũ trụ cấp 1 bằng $$7{,}9\,\text{km/s}$$, cấp 2 bằng $$11{,}2\,\text{km/s}$$, cấp 3 bằng $$42{,}1\,\text{km/s}$$).

**Bài toán 1.** An và Ba cùng chạy trên một quãng đường. An chạy với tốc độ $$5\,\text{km/h}$$ trong nửa đầu của quãng đường và $$6\,\text{km/h}$$ trong nửa sau của quãng đường, còn Ba chạy với tốc độ $$5\,\text{km/h}$$ trong nửa thời gian đầu và $$6\,\text{km/h}$$ trong nửa thời gian sau. Hỏi bạn nào có tốc độ trung bình lớn hơn?

*Lời giải đại số.* Gọi $$x$$ là độ dài quãng đường (km). Thời gian chạy của An là $$\frac{x}{10} + \frac{x}{12}$$ (giờ), nên tốc độ trung bình của An là:

$$\frac{x}{\frac{x}{10} + \frac{x}{12}} = \frac{2}{\frac{1}{5} + \frac{1}{6}} \text{ (km/h)}.$$

Tốc độ trung bình của Ba là $$\frac{5+6}{2}$$ (km/h). Theo bất đẳng thức giữa trung bình cộng và trung bình điều hòa với $$a, b > 0$$:

$$\frac{2}{\frac{1}{a} + \frac{1}{b}} \le \frac{a+b}{2},$$

ta kết luận **Ba chạy với tốc độ trung bình lớn hơn**.

*Lời giải THCS (trang 63).* Đoạn đường Ba chạy với tốc độ $$6\,\text{km/h}$$ dài hơn đoạn chạy với tốc độ $$5\,\text{km/h}$$ (vì thời gian chạy trên hai đoạn như nhau). Như vậy Ba chạy hơn một nửa quãng đường với tốc độ $$6\,\text{km/h}$$, trong khi An chạy đúng một nửa quãng đường với tốc độ $$5\,\text{km/h}$$, nên Ba chạy nhanh hơn.

### 1.2. Tốc độ tức thời

Đồng hồ tốc độ (công tơ mét, đăng ký sáng chế bởi Otto Schultze ngày 7/10/1902) đo tốc độ tại mỗi thời điểm thông qua mô-men xoắn của dòng điện xoáy tác dụng lên cốc nhôm gắn kim đồng hồ.

Nếu $$x(t)$$ là hàm biểu diễn quãng đường đi được của chất điểm theo thời gian $$t$$, xét số gia thời gian $$\Delta t$$ rất nhỏ thì tốc độ trung bình trên đoạn thời gian này là:

$$\frac{x(t + \Delta t) - x(t)}{\Delta t}.$$

Khi cho $$\Delta t \to 0$$ (chuyển qua giới hạn), ta thu được **tốc độ tức thời** tại thời điểm $$t$$, gọi là **đạo hàm** của $$x(t)$$ tại $$t$$:

$$x'(t) = \lim_{\Delta t \to 0} \frac{x(t + \Delta t) - x(t)}{\Delta t}.$$

**Ví dụ 1.** Với $$x(t) = t$$, ta có $$x'(t) = \lim_{\Delta t \to 0} \frac{(t+\Delta t)-t}{\Delta t} = 1$$.

**Ví dụ 2.** Với $$x(t) = t^2$$:

$$x'(t) = \lim_{\Delta t \to 0} \frac{(t+\Delta t)^2 - t^2}{\Delta t} = \lim_{\Delta t \to 0} \frac{2t\Delta t + \Delta t^2}{\Delta t} = 2t.$$

**Ví dụ 3.** Tính đạo hàm của $$x(t) = \frac{1}{t}$$ (dành cho bạn đọc tự tính).

**Ví dụ 4 (Đạo hàm của hàm mũ).** Với $$x(t) = e^t$$:

$$x'(t) = \lim_{\Delta t \to 0} \frac{e^{t+\Delta t} - e^t}{\Delta t} = \lim_{\Delta t \to 0} \frac{e^{\Delta t} - 1}{\Delta t} e^t = x'(0)e^t.$$

Từ định nghĩa $$e = \lim_{x \to \infty} \left(1 + \frac{1}{x}\right)^x = \lim_{t \to 0} (1+t)^{1/t}$$, đặt $$t := e^h - 1$$, ta có:

$$\lim_{h \to 0} \frac{e^h - 1}{h} = \lim_{t \to 0} \frac{t}{\ln(1+t)} = \frac{1}{\ln \lim_{t \to 0} (1+t)^{1/t}} = 1.$$

Vậy đạo hàm của hàm số mũ $$x(t) = e^t$$ bằng chính nó: $$(e^t)' = e^t$$.

### 1.3. Chuyển động nhanh dần đều

Xét vật rơi tự do không chịu lực cản không khí, với quãng đường $$s(t)$$, tốc độ $$v(t) := s'(t)$$ và gia tốc $$a(t) := v'(t)$$.

Theo **Định luật thứ hai của Newton**:

$$a = \frac{F}{m}, \qquad 1\,\text{N} = 1\,\frac{\text{kg}\cdot\text{m}}{\text{s}^2}.$$

Theo **Định luật vạn vật hấp dẫn**, lực hấp dẫn giữa Trái Đất và vật tỉ lệ thuận với khối lượng $$m$$ của vật, nên gia tốc rơi tự do $$g = \frac{F}{m}$$ không phụ thuộc vào khối lượng của vật (xấp xỉ $$g = 9{,}8\,\text{m/s}^2$$).

Từ $$v'(t) = g$$ và $$v(0) = 0$$, ta suy ra $$v(t) = gt$$ và:

$$s(t) = \frac{g}{2}t^2.$$

### 1.4. Mối liên hệ giữa tốc độ và quãng đường

Nếu chuyển động đều với $$v(t) = c$$, quãng đường đi được từ $$t_0$$ đến $$t_1$$ là $$s(t_0; t_1) = c(t_1 - t_0)$$, bằng diện tích hình chữ nhật giới hạn bởi $$y = 0, y = c, t = t_0, t = t_1$$.

Với chuyển động rơi tự do $$v(t) = gt$$, khi chia nhỏ khoảng thời gian $$[t_0, t_1]$$ và coi trên mỗi đoạn ngắn vật chuyển động đều, ta được hình bậc thang xấp xỉ diện tích hình thang giới hạn bởi đồ thị $$y = gt$$. Khi khoảng chia càng nhỏ, diện tích hình bậc thang tiệm cận tới diện tích $$S(t_0; t_1)$$ dưới đường $$y = gt$$.

![Xấp xỉ quãng đường bằng diện tích hình bậc thang](/public/pi/tap4-so04/figures/derivative-riemann-area.svg)

### 1.5. Nghịch lý mũi tên của Zeno

Trong **Nghịch lý mũi tên**, Zeno cho rằng tại mỗi khoảnh khắc thời gian, mũi tên chiếm đúng một khoảng không gian bằng kích thước của nó nên đứng yên tại khoảnh khắc đó; từ đó ông suy luận mũi tên đang bay là bất động.

Aristotle (384 TCN – 322 TCN) chỉ ra điểm mấu chốt: nghịch lý giả định thời gian được tạo thành từ những khoảnh khắc rời rạc không thể chia nhỏ. Giải tích cổ điển hóa giải sự "vênh" giữa mô hình toán học và tự nhiên bằng khái niệm **chuyển qua giới hạn** $$x'(t_0) = \lim_{\Delta t \to 0} \frac{x(t_0+\Delta t)-x(t_0)}{\Delta t}$$, trong đó ta không thay trực tiếp $$\Delta t = 0$$ mà xét giới hạn theo ngôn ngữ $$\varepsilon$$–$$\delta$$.

## Tài liệu tham khảo

1. Wikipedia: `https://vi.wikipedia.org/`
2. Sách giáo khoa Vật lý 10, NXB Giáo dục.

## Bài tập

1. Bạn Ngọc đi xe đạp về hướng Tây với tốc độ $$10\,\text{km/h}$$. Nếu bạn ấy bắt đầu đi lúc 6 giờ tại điểm cách tôi $$1\,\text{km}$$ về hướng Đông thì bạn ấy sẽ ở đâu lúc 6 giờ 30 phút?
2. Hai tên cướp ngân hàng bỏ trốn vào lúc 12 giờ trưa, đi xe máy với tốc độ $$130\,\text{km/h}$$ về hướng Nam. Lúc 12 giờ 15 phút, các cảnh sát từ đồn công an ở cách ngân hàng $$1\,\text{km}$$ về hướng Bắc lái xe đuổi theo với tốc độ $$200\,\text{km/h}$$. Các cảnh sát bắt được những tên cướp khi nào và ở đâu?
3. Hai bạn $$A$$ và $$B$$ sau khi dạo chơi về kể lại hành trình của mình như sau:
   - *a)* $$A$$ đi trên một nửa quãng đường với vận tốc $$4\,\text{km/h}$$, còn trong một nửa thời gian của chuyến đi thì đi với vận tốc $$5\,\text{km/h}$$.
   - *b)* $$B$$ đi trên một nửa quãng đường với vận tốc $$5\,\text{km/h}$$, còn trong một nửa thời gian của chuyến đi thì đi với vận tốc $$4\,\text{km/h}$$.
   Hỏi trong hai người có ai có nhầm lẫn gì không?
4. Trên một con dốc có góc nghiêng khoảng $$12^\circ$$, một chiếc xe không ma sát bắt đầu lăn xuống từ trạng thái đứng yên tại $$s = 0$$, sau $$t$$ giây đi được quãng đường $$s(t) = t^2$$ (m). Tại thời điểm 10 giây sau khi lăn, chiếc xe có tốc độ bằng bao nhiêu theo đơn vị $$\text{km/h}$$?
5. Bạn Việt nhảy bật trên một tấm bạt lò xo đàn hồi với mặt bạt cách mặt đất $$1\,\text{m}$$. Nếu tấm bạt hất bạn Việt lên trên với vận tốc ban đầu là $$10\,\text{m/s}$$, thì sau 1 giây độ cao của bạn ấy so với mặt đất là bao nhiêu và độ cao cực đại của bạn ấy so với mặt đất là bao nhiêu?
6. Tính đạo hàm của các hàm số $$a^x, \ln x, \sin x, \cos x$$ bằng định nghĩa.

### Lời giải, đáp án một số bài tập (trang 63)

- **Bài 5.** Phương trình chuyển động:

$$s(t) = s_0 + v_0 t + \frac{at^2}{2} \approx 1 + 10t - 4{,}9 t^2.$$

Tại $$t = 1$$: $$s(1) \approx 6{,}1\,\text{m}$$; độ cao cực đại $$s_{\max} \approx -\frac{\Delta}{4A} \approx 6{,}1\,\text{m}$$. Vậy sau 1 giây, Việt ở vị trí cao nhất so với mặt đất, khoảng $$6{,}1\,\text{m}$$.

- **Bài 6.**

$$(a^x)' = \lim_{\Delta x \to 0} \frac{a^{x+\Delta x} - a^x}{\Delta x} = a^x \ln a \cdot \lim_{h \to 0} \frac{e^h - 1}{h} = a^x \ln a \quad (\text{với } h = \Delta x \ln a).$$

Với $$\sin x$$ và $$\cos x$$, bài toán đưa về tính giới hạn $$\lim_{h \to 0} \frac{\sin h}{h}$$. So sánh diện tích hình quạt tròn chắn bởi góc $$x$$ và các tam giác tương ứng với $$0 < x < \frac{\pi}{2}$$, ta có $$\sin x < x < \tan x$$, hay $$1 < \frac{x}{\sin x} < \frac{1}{\cos^2 x}$$, suy ra $$\lim_{h \to 0} \frac{\sin h}{h} = 1$$.
