---
layout: pi_article
issue_slug: "tap2-so09"
volume: 2
issue: 9
year: 2018
slug: "hoc-lap-trinh-scratch-bai-15"
section: "Toán của Bi"
title: "Học lập trình Scratch - Bài 15: Thi chạy marathon"
author: "Bùi Việt Hà"
pages: "58–63"
lang: vi
permalink: /pi/tap2-so09/hoc-lap-trinh-scratch-bai-15/
---

# BÀI 15: THI CHẠY MARATHON

## Mục tiêu

Học xong bài này em sẽ biết:

– Biến nhớ hệ thống `timer`.

– Điều khiển thời gian chính xác theo đồng hồ máy tính.

– Thiết kế một chương trình, phần mềm hoàn chỉnh sử dụng nhiều công cụ khác nhau như biến nhớ, thông điệp.

## Nội dung bài học

### 1. Mô tả yêu cầu và kịch bản chương trình

Trong bài học cuối cùng này, chúng ta sẽ cùng nhau thiết kế một chương trình, trò chơi hấp dẫn: thi chạy Marathon.

Các nhân vật của chúng ta sẽ bao gồm:

– Giáo viên, đồng thời là trọng tài của cuộc thi chạy Marathon.

– Hai bạn nhỏ (tên là Lan và Hùng) là những người tham gia chạy thi.

Ở vị trí xuất phát, hai bạn của chúng ta đứng ở bên trái màn hình. Khi giáo viên hô "Bắt đầu chạy!" thì hai bạn sẽ đồng thời xuất phát và chạy sang bên phải. Mỗi người chạy với vận tốc cố định. Đích là cạnh bên phải.

Phía trên là hai đồng hồ thời gian chính xác của hai người chơi (`Time-1`, `Time-2`).

Khi cả hai đã kết thúc phần thi của mình, giáo viên căn cứ vào đồng hồ thời gian thông báo ai là người chiến thắng. Nếu cả hai cùng về đích thì giáo viên tuyên bố cả hai cùng chiến thắng.

### 2. Thiết kế nhân vật

Hai nhân vật chính Lan và Hùng em có thể lấy từ kho của Scratch. Chú ý lấy từ nhóm **Walking** để có thể mô phỏng tốt việc chạy thi. Nhân vật giáo viên thì có thể lấy một hình ảnh bất kỳ.

Sắp xếp các nhân vật như hình ảnh mô tả yêu cầu chương trình phía trên. Chú ý vị trí ban đầu của Lan và Hùng phải có cùng tọa độ $$X$$.

### 3. Thiết lập đồng hồ thời gian hệ thống

Trong bài học này, chúng ta sẽ học được cách thiết lập thời gian chính xác hơn dựa trên các hàm cảm biến thời gian của Scratch. Đó là 2 lệnh `timer` và `reset timer`. Ý nghĩa các lệnh này ghi trong bảng sau.

| Lệnh | Ý nghĩa |
| :--- | :--- |
| `timer` | Biến nhớ này luôn tăng theo nhịp xung đồng hồ máy tính, chạy rất chính xác, tính theo giây. |
| `reset timer` | Lệnh này có tác dụng làm cho biến `timer` tính lại từ 0. |

Trong ví dụ sau, biến nhớ `Time-1` sẽ ghi thời gian được tính theo `timer`, chạy theo nhịp đồng hồ hệ thống máy tính nên rất chính xác:

```scratch
reset timer
set [Time-1 v] to (timer)
```

### 4. Thiết kế biến nhớ hệ thống

Các biến nhớ hệ thống của chương trình rất quan trọng. Hệ thống biến nhớ này sẽ giúp chúng ta lập trình dễ dàng theo yêu cầu của chương trình.

Các biến nhớ đều được chia đều cho hai nhân vật chính. Các biến nhớ có số 1 là của nhân vật Lan, có số 2 là của nhân vật Hùng.

| Biến nhớ | Ý nghĩa |
| :--- | :--- |
| `Speed-1`, `Speed-2` | Tốc độ chạy của hai nhân vật chính. Các giá trị này được gán lại ngẫu nhiên tại mỗi lần chạy chương trình. |
| `Time-1`, `Time-2` | Thời gian chạy của hai nhân vật chính, được tính chính xác theo biến hệ thống `timer`. |
| `Stop-1`, `Stop-2` | Trạng thái của hai nhân vật chạy: `= 0`, chưa đến đích, chưa hoặc đang chạy; `= 1`, đã đến đích, kết thúc cuộc chạy thi. |

### 5. Thiết kế lập trình chi tiết

#### a) Lập trình cho giáo viên bắt đầu cuộc thi

Khi bắt đầu chương trình, giáo viên – trọng tài sẽ làm các công việc chuẩn bị như:

– Đặt lại các giá trị thời gian cho hai nhân vật về 0.

– Hô chuẩn bị cuộc chạy thi.

– Sau tiếng súng khẩu lệnh ngắn, giáo viên sẽ gửi thông điệp **Bắt đầu chạy!** để thông báo chính xác thời điểm bắt đầu cuộc thi.

```scratch
when green flag clicked
set [Time-1 v] to [0]
set [Time-2 v] to [0]
say [Chuẩn bị chạy thi Marathon.] for (4) secs
play sound [Pop v]
broadcast [Bắt đầu chạy! v]
say [Bắt đầu chạy !]
```

#### b) Lập trình điều khiển nhân vật chạy thi

Đối với hai nhân vật chính, chương trình mô tả việc chạy thi sẽ bắt đầu sau khi nhận được thông điệp **Bắt đầu chạy!**. Sẽ chỉ có hai lệnh `move` và chuyển trang phục tiếp theo `next costume` nằm trong một vòng lặp `forever`. Giá trị trong tham số của lệnh `move` chính là tốc độ chạy của nhân vật.

```scratch
when I receive [Bắt đầu chạy! v]
set [Speed-1 v] to (pick random (1) to (5))
forever
    move (Speed-1) steps
    next costume
```

Điều kiện tới đích là khi người chạy chạm vào cạnh phải của sân khấu. Khi giá trị của hàm `<touching [edge v] ?>` bằng Đúng, tức là đã tới đích. Khi chạm đích, chương trình sẽ phải dừng lại ngay lập tức bởi lệnh `stop [this script v]`.

```scratch
if <touching [edge v] ?> then
    stop [this script v]
```

Đoạn chương trình trên cần đưa vào chương trình điều khiển nhân vật chạy như sau:

```scratch
when I receive [Bắt đầu chạy! v]
set [Speed-1 v] to (pick random (1) to (5))
forever
    move (Speed-1) steps
    next costume
    if <touching [edge v] ?> then
        stop [this script v]
    end
```

#### c) Điều khiển thời gian chạy thi và trạng thái chạy thi

Đây là lúc thiết lập khó nhất của chương trình. Chúng ta sẽ cùng phân tích và điều khiển thời gian chạy của nhân vật sao cho hợp lý và chính xác nhất.

Trước tiên là vai trò của biến nhớ `Stop-1`, `Stop-2`. Hai biến nhớ này chỉ ra trạng thái của nhân vật là đang chạy hay đã kết thúc rồi.

Khi bắt đầu vào chương trình, biến nhớ này được gán `= 0`.

```scratch
when green flag clicked
set x to (-210)
set [Stop-1 v] to [0]
```

Khi nhân vật chạm đích, biến nhớ này lập tức sẽ được gán giá trị `1`. Đây là đoạn chương trình hoàn chỉnh điều khiển nhân vật chạy thi:

```scratch
when I receive [Bắt đầu chạy! v]
set [Speed-1 v] to (pick random (1) to (5))
forever
    move (Speed-1) steps
    next costume
    if <touching [edge v] ?> then
        set [Stop-1 v] to [1]
        play sound [pop v] until done
        stop [this script v]
    end
```

Bây giờ, chúng ta quay lại việc điều khiển đồng hồ chạy của các nhân vật. Khi nhận được thông điệp **Bắt đầu chạy!** thì đồng hồ này bắt đầu làm việc.

Lệnh `set [Time-1 v] to (timer)` sẽ được thực hiện liên tục suốt trong thời gian giá trị `Stop-1 = 0`.

Đoạn chương trình tính và điều khiển thời gian chạy của nhân vật sẽ như sau:

```scratch
when I receive [Bắt đầu chạy! v]
repeat until <(Stop-1) = [1]>
    set [Time-1 v] to (timer)
end
```

*Chú ý:* Lệnh thiết lập lại thời gian `reset timer` sẽ được thực hiện bởi giáo viên.

#### d) Trọng tài xử lý sau khi kết thúc

Cuối cùng là lập trình cho trọng tài xử lý sau khi cả hai nhân vật đều đã tới đích. Điều kiện để bắt đầu xử lý là cả hai nhân vật đều phải đã tới đích, tức là cả hai biến nhớ `Stop-1`, `Stop-2` đều phải `= 1`. Điều kiện logic là:

`<(Stop-1) = [1]> and <(Stop-2) = [1]>`

Lệnh này em có thể thiết lập từ nhóm lệnh **Operators** với hai lệnh `and` và `=`.

Chương trình xử lý cuối cùng sẽ như sau:

```scratch
when I receive [Bắt đầu chạy! v]
reset timer
wait until <<(Stop-1) = [1]> and <(Stop-2) = [1]>>
if <(Time-1) > (Time-2)> then
    say [Chúc mừng bạn Hùng đã chiến thắng] for (4) secs
    stop [all v]
end
if <(Time-2) > (Time-1)> then
    say [Chúc mừng bạn Lan đã chiến thắng] for (4) secs
    stop [all v]
end
if <(Time-1) = (Time-2)> then
    say [Chúc mừng cả 2 bạn đã chiến thắng] for (4) secs
end
stop [all v]
```

Câu hỏi cuối cùng cho em: vì sao lệnh `reset timer` phải đưa cho giáo viên – trọng tài thực hiện, mà không cho từng nhân vật Lan và Hùng thực hiện?

### 6. Các mở rộng của chương trình

Em hãy mở rộng chương trình theo các hướng và yêu cầu sau:

1. Mỗi nhân vật khi chạy đến đích thì kêu lên "Ura, đến rồi!".
2. Tìm âm thanh chính xác mô phỏng khẩu lệnh bắt đầu chạy của trọng tài.
3. Thay đổi luật chơi, yêu cầu mỗi nhân vật phải chạy hai vòng quanh sân khấu, tức là chạy đến cạnh phải sau đó quay đầu chạy về đến cạnh trái thì kết thúc.
4. Tổng quát cho luật chơi, mỗi nhân vật phải chạy đúng $$n$$ vòng quanh sân khấu, trong đó $$n$$ là số tự nhiên bất kỳ $$> 1$$.
