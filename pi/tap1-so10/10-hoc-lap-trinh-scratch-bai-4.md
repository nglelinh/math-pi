---
layout: pi_article
issue_slug: "tap1-so10"
volume: 1
issue: 10
year: 2017
slug: "hoc-lap-trinh-scratch-bai-4"
section: "Toán của Bi"
title: "Học lập trình Scratch - Bài 4: Cá bơi"
author: "Bùi Việt Hà"
pages: "52-58"
lang: vi
permalink: /pi/tap1-so10/hoc-lap-trinh-scratch-bai-4/
---

## Bài 4. Cá bơi

**Mục tiêu:**

Học xong bài này em sẽ biết:

– Ý nghĩa của lệnh tạo số ngẫu nhiên.

– Ứng dụng của lệnh tạo số ngẫu nhiên trong rất nhiều chương trình.

– Mô tả đàn cá bơi dưới nước như cảnh thật.

## Nội dung bài học

### 1. Ý nghĩa của lệnh lấy số ngẫu nhiên

Lệnh `pick random` nằm trong nhóm lệnh **Operators** có vai trò rất quan trọng trong lập trình Scratch. Lệnh này có 2 tham số có thể nhập trực tiếp là **Giá trị đầu** và **Giá trị cuối**:

```text
pick random (1) to (10)
```

Lệnh (biến nhớ hệ thống) này sẽ trả lại 1 giá trị số ngẫu nhiên nằm giữa 2 giá trị đầu và cuối. Trên thực tế có rất nhiều bài toán yêu cầu các số hoặc các hiện tượng ngẫu nhiên.

Một số ví dụ sử dụng lệnh tạo số ngẫu nhiên:

– Thiết lập cho nhân vật hiển thị tại 1 vị trí ngẫu nhiên trên màn hình:

```text
set x to (pick random (-240) to (240))
set y to (pick random (-180) to (180))
```

– Thiết lập cho nhân vật 1 vị trí ngẫu nhiên ở phía trên (để sau đó sẽ rơi xuống):

```text
set x to (pick random (-240) to (240))
set y to (180)
```

– Thiết lập cho nhân vật 1 vị trí ngẫu nhiên ở phía dưới màn hình (để sau đó sẽ bay lên trên):

```text
set x to (pick random (-240) to (240))
set y to (-180)
```

– Thiết lập cho nhân vật 1 vị trí ngẫu nhiên ở bên trái màn hình (để sau đó sẽ chuyển động sang phải):

```text
set x to (-240)
set y to (pick random (-180) to (180))
```

– Thiết lập cho nhân vật 1 vị trí ngẫu nhiên ở bên phải màn hình (để sau đó sẽ chuyển động sang trái):

```text
set x to (240)
set y to (pick random (-180) to (180))
```

Và còn rất nhiều ứng dụng thực tế nữa của lệnh này.

### 2. Thiết lập nhân vật cho chương trình

Chúng ta bắt đầu dự án mới của chương trình **Cá bơi** bằng cách thiết lập nên sân khấu và các nhân vật chính cho chương trình.

a) Nền sân khấu có tên `Underwater`.

b) Các nhân vật chính bao gồm 7 loại cá: `Fish1`, `Fish2`, `Fish3`, `Octopus`, `Shark`, `Crab`, `Starfish`.

c) Mô tả sơ bộ yêu cầu của chương trình.

| STT | Nhân vật | Mô tả yêu cầu |
| :--- | :--- | :--- |
| 1 | Cá (fish) | Cá con chuyển động ngẫu nhiên và di chuyển khắp toàn màn hình. Các con cá này không bao giờ bơi lộn ngược (lúc nào mắt cũng ở phía trên). |
| 2 | Cua (crab) | Cua luôn chuyển động ngang xung quanh màn hình, từ trái sang phải và từ phải sang trái. Thỉnh thoảng Cua sẽ thở và phun bọt khí lên trên. Khi bọt khí xuất hiện, các cá con và cá mập sẽ lao vào để đớp khí. |
| 3 | Sứa (starfish) | Cá sứa (hình sao) chuyển động chậm, nhẹ nhàng ở nửa phía dưới đáy biển. |
| 4 | Bạch tuộc (octopus) | Bạch tuộc luôn chuyển động chậm từ trái sang phải, vừa chuyển động vừa quẫy các đuôi của mình. |
| 5 | Cá mập (shark) | Cá mập bơi nhanh và hung hăng toàn màn hình. Cá mập thường xuyên có những cú xoay người 360 độ. Miệng cá mập luôn há to để đớp mồi. |

### 3. Lập trình cho cá con

Chúng ta hãy bắt đầu lập trình cho 3 chú cá con nhé. Chỉ cần lập trình cho 1 con bất kỳ.

– Yêu cầu cá con không bao giờ bơi lộn ngược sẽ được thực hiện bởi lệnh thiết lập kiểu quay của nhân vật. Lệnh sau sẽ thiết lập kiểu quay của cá con là trái - phải, tức là không bao giờ lộn ngược xuống:

```text
set rotation style [left-right]
```

Đoạn chương trình điều khiển cá con chuyển động vĩnh viễn trên màn hình là:

```text
forever
  move (5) steps
  if on edge, bounce
```

Tuy nhiên để thiết lập sự ngẫu nhiên cho chuyển động chúng ta sẽ thay đổi giá trị số bước trong lệnh trên, không để cố định 5, mà thay bằng một số ngẫu nhiên từ 3 đến 10. Em sẽ có đoạn chương trình ban đầu điều khiển cá như sau:

```text
set rotation style [left-right]
forever
  move (pick random (3) to (10)) steps
  if on edge, bounce
```

Chương trình trên chỉ cho phép cá chuyển động theo chiều ngang. Chúng ta sẽ thêm một số lệnh để cá có thể chuyển động lên, xuống:

- Cá sẽ xoay trái trong khoảng ngẫu nhiên từ 5 đến 50 độ trong khi vẫn đi về phía trước:

```text
repeat (pick random (5) to (50))
  turn left (1) degrees
  move (5) steps
  if on edge, bounce
```

- Cá sẽ xoay phải trong khoảng ngẫu nhiên từ 5 đến 50 độ trong khi vẫn đi về phía trước:

```text
repeat (pick random (5) to (50))
  turn right (1) degrees
  move (5) steps
  if on edge, bounce
```

Hai đoạn chương trình này sẽ được chèn vào chương trình chính để điều khiển các con cá con chuyển động lên, xuống ngẫu nhiên cùng với chuyển động ngang. Tổng kết lại ta sẽ có đoạn chương trình hoàn chỉnh điều khiển cá con chuyển động ngẫu nhiên dưới nước, đúng theo yêu cầu của chương trình.

Từ đoạn chương trình này em hãy sao chép sang cho 2 con cá con còn lại và như vậy đã hoàn thành phần lập trình điều khiển 3 chú cá con.

### 4. Lập trình cho Cua

Chúng ta sẽ lập trình điều khiển Cua.

Cua luôn ở đáy biển nên vị trí tọa độ $$y$$ sẽ luôn cố định. Chúng ta sẽ lập trình cho Cua chuyển động ngang trên màn hình, nếu gặp cạnh thì bật lại. Tương tự như cá, chúng ta sẽ đưa vào chương trình yếu tố ngẫu nhiên. Chú ý: Cua luôn hướng càng lên trên, do đó cần đặt kiểu xoay của Cua cũng là trái - phải.

Đoạn chương trình điều khiển Cua có thể đơn giản như sau:

```text
set rotation style [left-right]
forever
  move (pick random (1) to (5)) steps
  next costume
  if on edge, bounce
```

Cua chuyển động ngang ngẫu nhiên và thay đổi trang phục để mô tả 2 càng mở ra khép lại. Cua sẽ chỉ chuyển động ngang dưới đáy biển.

### 5. Lập trình cho Bạch tuộc

Theo yêu cầu Bạch tuộc sẽ luôn chuyển động chậm từ trái sang phải màn hình. Bạch tuộc có bộ râu luôn ngọ nguậy để săn mồi. Bạch tuộc cũng chỉ chuyển động ngang, nhưng khi gặp cạnh phải thì sẽ xuất hiện lại từ cạnh bên trái.

Đoạn chương trình mô tả Bạch tuộc chuyển động chậm từ trái sang phải, sau mỗi 0,5 giây thì ngọ nguậy đuôi (`wait (0.5) secs`, `next costume`).

### 6. Lập trình cho Sứa (cá sao)

Theo yêu cầu thì Sứa là con vật rất hiền lành, chuyển động chậm ở nửa dưới đáy biển. Một đoạn chương trình được viết riêng để mô tả Sứa thở nhịp nhàng trong quá trình bơi (`wait (0.5) secs`, `next costume`).

Phần điều khiển chính của Sứa cần chú ý 2 điều:

– Khi bắt đầu chương trình, thiết lập Sứa xuất hiện ở một vị trí bất kỳ trong nửa dưới màn hình (có tọa độ $$y < 0$$).

– Mỗi khi Sứa đi vào khu vực nửa trên màn hình (tọa độ $$y > 0$$) thì lập tức điều khiển cho Sứa lùi lại 10 bước, xoay phải 45 độ và đi tiếp. Điều này sẽ đảm bảo Sứa không bao giờ đi vào khu vực nửa trên màn hình.

### 7. Lập trình cho Cá mập

Lập trình cho Cá Mập là khó nhất trong chương trình này. Chúng ta cùng thực hiện ngay bây giờ nhé.

Một đoạn chương trình mô tả Cá Mập há miệng đớp mồi sau mỗi 0,2 giây.

Để mô tả cá Mập đi nhanh và xoay tròn 360 độ chúng ta dùng 2 đoạn chương trình:

- Đoạn chương trình mô tả chuyển động ngang bình thường, ngẫu nhiên của cá Mập, nhưng với vận tốc lớn hơn (từ 10–20 bước đi mỗi lần dịch chuyển).
- Đoạn chương trình mô tả cá Mập xoay phải 360 độ, vừa xoay vừa di chuyển: 1 vòng xoay được thực hiện bởi 36 vòng lặp, mỗi vòng lặp xoay 10 độ và đi ngẫu nhiên số bước từ 5–10 bước để tạo hiệu ứng quẫy tròn dũng mãnh.

Chương trình chính sẽ sử dụng 2 đoạn chương trình trên, kết hợp thêm cả chương trình cho Cá Mập xoay trái 360 độ nữa.

**Chú ý sau cùng:**

Yêu cầu *"thỉnh thoảng Cua sẽ thở và phun bọt khí lên trên. Khi bọt khí xuất hiện, các cá con và cá mập sẽ lao vào để đớp khí"* vượt quá trình độ của bài học này. Chúng ta sẽ quay lại yêu cầu này trong một bài học khác các em nhé.
