---
layout: pi_article
issue_slug: "tap2-so02"
volume: 2
issue: 2
year: 2018
slug: "hoc-lap-trinh-scratch-bai-8"
section: "Toán của Bi"
title: "Học lập trình Scratch. Bài 8: Mèo ăn Táo"
author: "Bùi Việt Hà"
pages: "59-64"
lang: vi
permalink: /pi/tap2-so02/hoc-lap-trinh-scratch-bai-8/
---

## Mục tiêu

Học xong bài này em sẽ biết:
- Cách điều khiển nhân vật chuyển động bằng cách nháy chuột.
- Cảm biến màu sắc và cảm biến va chạm.
- Thiết kế 1 trò chơi hoàn chỉnh: **Mèo ăn Táo**.

## Nội dung bài học

### 1. Có thể dùng chuột điều khiển nhân vật được không?

Trong bài học 5, em đã biết cách điều khiển nhân vật chuyển động bằng bàn phím. Hôm nay em sẽ biết thêm cách điều khiển nhân vật bằng chuột máy tính qua 2 lệnh liên quan:

- `mouse down?` (*Nhóm lệnh cảm biến*): Khi người dùng nháy chuột thì lệnh này nhận giá trị **Đúng** (`true`), ngược lại khi không nháy chuột luôn có giá trị **Sai** (`false`).
- `point towards [mouse-pointer v]` (*Nhóm lệnh chuyển động*): Nhân vật sẽ xoay về hướng của con trỏ chuột.

Ví dụ đoạn chương trình giúp nhân vật quay về hướng vị trí vừa nháy chuột và tiến lên 5 bước mỗi khi nháy chuột:

```scratch
forever
  if <mouse down?> then
    point towards [mouse-pointer v]
    move (5) steps
  end
```

### 2. Cảm biến màu sắc

Khi nhân vật tiếp xúc với một màu sắc nào đó thì lệnh cảm biến màu sắc `touching color [#...]?` sẽ lập tức trả lại giá trị **Đúng**, ngược lại luôn là **Sai**. Để chọn màu cần cảm biến, nháy chuột vào ô màu trong khối lệnh rồi nháy chuột lên vị trí có màu đó bên trong cửa sổ Scratch.

Ví dụ: Nếu nhân vật tiếp xúc với màu vàng thì nói *"Màu vàng đây rồi."*:

```scratch
if <touching color [#ffff00]?> then
  say [Màu vàng đây rồi.] for (2) secs
```

### 3. Cảm biến va chạm

Cảm biến va chạm `touching [... v]?` nhận biết thời điểm nhân vật va chạm với một trong 3 loại đối tượng trên màn hình:
1. `mouse-pointer`: va chạm với con trỏ chuột;
2. `edge`: va chạm với cạnh sân khấu;
3. Tên nhân vật khác (ví dụ `Apple`): va chạm với nhân vật khác.

Ví dụ: Khi Mèo va chạm với quả Táo thì kêu meo meo:

```scratch
if <touching [Apple v]?> then
  play sound [meow v]
```

### 4. Thiết kế trò chơi Mèo ăn Táo

**Yêu cầu trò chơi:**
- Nhân vật chính là **Mèo con** (góc trái dưới sân khấu) và **quả Táo** (góc phải trên sân khấu).
- Em điều khiển Mèo bằng chuột để đi đến chỗ quả Táo và ăn Táo. Nếu đến được Táo, Mèo sẽ kêu meo meo, nói *"Meo meo Táo ngon quá"* và chương trình dừng lại.
- Trên sân khấu có các đống rơm nhiều màu sắc nằm ngẫu nhiên. Nếu chạm vào một đống rơm, Mèo sẽ kêu *"Ối ối"* và chương trình dừng lại.

**Các bước thực hiện:**

1. **Thiết kế nhân vật:** Bổ sung nhân vật quả Táo (`Apple`) vào chương trình cùng với nhân vật Mèo con có sẵn.
2. **Thiết kế nền sân khấu:** Chọn *Stage → Backdrops*, dùng công cụ bút vẽ tự do dạng điểm (*bitmap*), chọn kích thước nét và các màu sắc khác nhau để vẽ các đống rơm trên nền sân khấu.
3. **Thu âm trực tiếp âm thanh cho Mèo:** Chọn nhân vật Mèo → tab *Sounds* → nháy biểu tượng micro để thu âm thanh *"ối ối"* và đặt tên là `Ối`.
4. **Lập trình điều khiển Mèo bằng chuột:**

```scratch
when green flag clicked
forever
  if <mouse down?> then
    point towards [mouse-pointer v]
    move (5) steps
  end
```

5. **Khi Mèo va chạm vào các đống rơm** (lặp lại tương tự cho từng màu đống rơm):

```scratch
if <touching color [#800040]?> then
  play sound [Ối v] until done
  stop [all v]
```

6. **Khi Mèo gặp Táo:**

```scratch
when green flag clicked
forever
  if <touching [Apple v]?> then
    play sound [meow v]
    say [Meo meo Táo ngon quá.] for (2) secs
    stop [all v]
  end
```

Em hãy hoàn thiện trò chơi rất thú vị này nhé! Hẹn gặp lại trong bài học tiếp theo với những chương trình, trò chơi mới.
