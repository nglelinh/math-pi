---
layout: pi_article
issue_slug: "tap4-so09"
volume: 4
issue: 9
year: 2020
slug: "tro-choi-life"
section: "Toán học và Cuộc sống"
title: "Trò chơi Life"
author: "Paul Callahan (Người dịch: Nguyễn Thị Kim Quy)"
pages: "2–7"
lang: vi
permalink: /pi/tap4-so09/tro-choi-life/
---

*Trò chơi Life (Conway's Game of Life) được John Conway phát minh vào những năm 1970. Không có người chơi, không có thắng thua; khi các "quân cờ" được đặt ở vị trí ban đầu, luật chơi sẽ quyết định mọi thứ xảy ra sau đó.*

## 1. Luật chơi và khái niệm Automate tế bào

*Life* được chơi trên một lưới ô vuông vô tận theo mọi hướng. Mỗi ô có một trong hai trạng thái: **"sống"** (được đánh dấu) hoặc **"chết"** (để trống). Mỗi ô có vùng lân cận gồm $$8$$ ô kề với nó theo hàng ngang, hàng dọc và đường chéo. Ở mỗi bước thời gian, ta đếm số lượng ô sống trong $$8$$ ô lân cận của mỗi ô (tính đồng thời trước khi cập nhật):

1. Một ô **chết** kề với **đúng $$3$$ ô sống** sẽ trở thành ô sống (*sinh ra*).
2. Một ô **sống** kề với **$$2$$ hoặc $$3$$ ô sống** sẽ tiếp tục sống (*sống sót*).
3. Trong mọi trường hợp khác, ô trở thành ô chết hoặc tiếp tục chết (*quá chật chội* hoặc *cô đơn*).

*Life* là một ví dụ điển hình của **automate tế bào** (*cellular automaton*) — hệ thống trên lưới ô vuông với các quy tắc cục bộ. Đây là một trong những mô hình đơn giản nhất minh họa cho **"sự phức tạp nảy sinh"** (*emergent complexity*) hoặc **"hệ thống tự tổ chức"**: những hành vi cực kỳ phức tạp có thể xuất hiện từ vài quy tắc sơ đẳng.

## 2. Mẫu hình *R*-pentomino và các đối tượng tiêu biểu

Conway đã thử nghiệm nhiều mẫu nhỏ ban đầu; hầu hết sớm chết hoặc ổn định, riêng mẫu ***R*-pentomino** (gồm $$5$$ ô) biến đổi hỗn loạn qua hàng trăm bước và chỉ ổn định sau đúng **$$1103$$ bước**.

![Một số mẫu tiêu biểu trong Trò chơi Life](/public/pi/tap4-so09/figures/life-glider-still.svg)

Một số họ đối tượng thường gặp trong *Life*:
- **Tĩnh vật (*Still life*):** các mẫu giữ nguyên trạng thái qua từng bước (mỗi ô sống có $$2$$ hoặc $$3$$ hàng xóm sống, mỗi ô chết không có đúng $$3$$ hàng xóm sống). Ví dụ: **Khối** (hình vuông $$2 \times 2$$), **Tổ ong** (*beehive*), **Thuyền** (*boat*), **Tàu thủy** (*ship*), **Ổ bánh mì** (*loaf*).
- **Bộ dao động (*Oscillator*):** các mẫu lặp lại tuần hoàn sau một số bước nhất định, như *con cóc* (chu kỳ $$2$$), *pentadecathlon* (từ hàng $$10$$ ô sống tạo bộ dao động chu kỳ $$15$$), *pulsar* (chu kỳ $$3$$).
- **Tàu lượn (*Glider*) và tàu vũ trụ (*Spaceship*):** Tàu lượn chỉ gồm $$5$$ ô sống; sau $$4$$ bước, nó trở lại đúng hình dạng ban đầu nhưng dịch chuyển đi một ô theo đường chéo. Ngoài ra còn có các tàu vũ trụ cỡ nhẹ, trung bình, nặng dịch chuyển theo phương ngang/dọc.
- **Con thoi ong chúa (*Queen bee shuttle*):** thoáng xuất hiện ở bước $$774$$ của *R*-pentomino, di chuyển qua lại và sinh ra các tổ ong.

## 3. Súng tàu lượn, máy Turing và ứng dụng

Ban đầu, Conway treo thưởng cho ai tìm được một mẫu có dân số **tăng trưởng mãi mãi**. Giải thưởng nhanh chóng có chủ với hai thiết kế, nổi tiếng nhất là **"súng tàu lượn" (*glider gun*) chu kỳ $$30$$** (dựa trên va chạm của hai con thoi ong chúa để liên tục phóng ra các tàu lượn mới).

Các luồng tàu lượn có thể đóng vai trò tín hiệu để xây dựng các cổng logic (*AND, OR, NOT*), từ đó mô phỏng **mọi phép tính của máy tính hiện đại** (tính phổ dụng Turing) — thậm chí người ta đã chứng minh có thể tạo ra **cỗ máy vạn năng tự sinh sản** trong *Life*.

Nghiên cứu các mẫu hình của *Life* gợi mở nhiều hướng tiếp cận mới trong sinh học (hành vi tế bào, đàn kiến), giao thông, và khoa học máy tính về cách trật tự và cấu trúc nảy sinh từ các quy tắc đơn giản.
