---
layout: pi_article
issue_slug: "tap8-so04"
section: "Học cùng Pi"
title: "Trò chơi đoán suy nghĩ, sự ảo diệu của hệ nhị phân"
author: "Bùi Văn Biên"
pages: "20–23"
lang: vi
permalink: /pi/tap8-so04/tro-choi-doan-suy-nghi-su-ao-dieu-cua-he-nhi-phan/
---

*Bùi Văn Biên (Thành phố Nice, Pháp)*

Trong hành trình tìm kiếm cách làm cho môn Toán trở nên hấp dẫn hơn và gần gũi hơn đối với học sinh, việc kết hợp giữa kiến thức lý thuyết và ứng dụng là vô cùng quan trọng. Một trong những cách hiệu quả để kích thích sự quan tâm và hiểu biết của học sinh là khám phá Toán học thông qua các trò chơi. Trong bài viết này, bạn đọc sẽ được khám phá một trong những ứng dụng logic và khá thú vị của hệ nhị phân trong trò chơi đoán suy nghĩ.

## Trò chơi đoán suy nghĩ — mục đích và các bước tiến hành

Trò chơi được bắt đầu bằng việc Ảo thuật gia yêu cầu Người chơi chọn một trong số $$32$$ lá cờ của các nước đã chuẩn bị (đánh số từ $$0$$ đến $$31$$). Người chơi sẽ không nói cho Ảo thuật gia biết lá cờ được chọn. Nhiệm vụ của Ảo thuật gia là đoán đúng lá cờ mà Người chơi đã chọn.

![Bảng 32 quốc kỳ đánh số từ 0 đến 31 kèm mã nhị phân](/public/pi/tap8-so04/figures/fig01-he-nhi-phan-32-la-co.svg)

Để đoán đúng lá cờ được chọn, Ảo thuật gia lần lượt đưa ra $$5$$ bảng (mỗi bảng gồm $$16$$ lá cờ) và hỏi Người chơi trả lời **"Có"** hoặc **"Không"** cho $$5$$ câu hỏi: *"Lá cờ mà bạn chọn có nằm trong dãy những lá cờ sau không?"*. Dựa vào dãy $$5$$ câu trả lời "Có"/"Không" đó, Ảo thuật gia xác định ngay lập tức và chính xác tuyệt đối lá cờ Người chơi đang nghĩ tới.

## Hệ nhị phân

Hệ thập phân (hệ đếm cơ số $$10$$) sử dụng $$10$$ chữ số từ $$0$$ đến $$9$$. Ví dụ:

$$1234 = 1 \times 1000 + 2 \times 100 + 3 \times 10 + 4 = 1 \times 10^3 + 2 \times 10^2 + 3 \times 10^1 + 4 \times 10^0.$$

Khác với hệ thập phân, **hệ nhị phân** (hệ đếm cơ số $$2$$) chỉ sử dụng hai ký tự số là $$0$$ và $$1$$ (mỗi chữ số gọi là một *bit*, tương ứng trạng thái "tắt" và "bật" của mạch điện tử). Ví dụ số nhị phân $$10101$$ được biểu diễn thành tổng các lũy thừa của $$2$$:

$$10101 = 1 \times 2^4 + 0 \times 2^3 + 1 \times 2^2 + 0 \times 2^1 + 1 \times 2^0 = 21.$$

**Chuyển từ hệ thập phân sang hệ nhị phân:** Chia liên tiếp cho $$2$$ cho đến khi thương bằng $$0$$, rồi viết các số dư theo thứ tự từ dưới lên trên. Ví dụ chuyển $$30$$ sang hệ nhị phân:

- $$30 : 2 = 15$$ dư $$0$$;
- $$15 : 2 = 7$$ dư $$1$$;
- $$7 : 2 = 3$$ dư $$1$$;
- $$3 : 2 = 1$$ dư $$1$$;
- $$1 : 2 = 0$$ dư $$1$$.

Từ đó biểu diễn nhị phân của $$30$$ là $$11110$$.

**Chuyển từ hệ nhị phân sang hệ thập phân:** Viết dãy bit từ phải sang trái tương ứng với $$2^0, 2^1, 2^2, \dots$$, bỏ qua các vị trí bit $$0$$ và cộng các giá trị tại vị trí bit $$1$$. Ví dụ với $$10101$$:

| Bước | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Bước 1 | $$1$$ | $$0$$ | $$1$$ | $$0$$ | $$1$$ |
| Bước 2 | $$2^4$$ | $$2^3$$ | $$2^2$$ | $$2^1$$ | $$2^0$$ |
| Bước 3 | $$16$$ | $$8$$ | $$4$$ | $$2$$ | $$1$$ |
| Bước 4 | $$16$$ | X | $$4$$ | X | $$1$$ |

Giá trị thập phân là $$16 + 4 + 1 = 21$$.

**Bảng chuyển đổi 32 số tự nhiên đầu tiên:**

| Hệ thập phân | Hệ nhị phân | Hệ thập phân | Hệ nhị phân |
| :---: | :---: | :---: | :---: |
| $$0$$ | $$0$$ | $$16$$ | $$10000$$ |
| $$1$$ | $$1$$ | $$17$$ | $$10001$$ |
| $$2$$ | $$10$$ | $$18$$ | $$10010$$ |
| $$3$$ | $$11$$ | $$19$$ | $$10011$$ |
| $$4$$ | $$100$$ | $$20$$ | $$10100$$ |
| $$5$$ | $$101$$ | $$21$$ | $$10101$$ |
| $$6$$ | $$110$$ | $$22$$ | $$10110$$ |
| $$7$$ | $$111$$ | $$23$$ | $$10111$$ |
| $$8$$ | $$1000$$ | $$24$$ | $$11000$$ |
| $$9$$ | $$1001$$ | $$25$$ | $$11001$$ |
| $$10$$ | $$1010$$ | $$26$$ | $$11010$$ |
| $$11$$ | $$1011$$ | $$27$$ | $$11011$$ |
| $$12$$ | $$1100$$ | $$28$$ | $$11100$$ |
| $$13$$ | $$1101$$ | $$29$$ | $$11101$$ |
| $$14$$ | $$1110$$ | $$30$$ | $$11110$$ |
| $$15$$ | $$1111$$ | $$31$$ | $$11111$$ |

## Bí mật của trò chơi đoán suy nghĩ

Ta đánh số $$32$$ lá cờ từ $$0$$ tới $$31$$ và biểu diễn mỗi số bằng đúng $$5$$ chữ số nhị phân. Mỗi câu hỏi thứ $$k$$ ($$k = 1, 2, 3, 4, 5$$) chứa đúng $$16$$ lá cờ có chữ số thứ $$k$$ (từ trái sang phải) trong biểu diễn nhị phân bằng $$1$$.

Ví dụ, tưởng tượng Người chơi chọn lá cờ **Việt Nam** (vị trí số $$18$$, có mã nhị phân $$10010$$). Khi đó lá cờ Việt Nam chỉ xuất hiện trong Câu hỏi 1 và Câu hỏi 4, nên Người chơi sẽ trả lời: **Có – Không – Không – Có – Không**. Ảo thuật gia thay "Có" bằng $$1$$ và "Không" bằng $$0$$:

| Dãy câu trả lời | Có | Không | Không | Có | Không |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Hệ nhị phân | $$1$$ | $$0$$ | $$0$$ | $$1$$ | $$0$$ |
| Lũy thừa của $$2$$ | $$2^4$$ | $$2^3$$ | $$2^2$$ | $$2^1$$ | $$2^0$$ |
| Giá trị tương ứng | $$16$$ | X | X | $$2$$ | X |

Tổng nhận được là $$16 + 2 = 18$$ — đúng vị trí lá cờ Việt Nam! Tương tự, lá cờ Canada ở vị trí $$2 = 00010_2$$ nên chỉ xuất hiện trong Câu hỏi 4.

Tổng quát, với $$2^n$$ lá cờ, ta chỉ cần đúng $$n$$ câu hỏi Có/Không (chẳng hạn $$16 = 2^4$$ lá cờ cần $$4$$ câu hỏi, $$32 = 2^5$$ lá cờ cần $$5$$ câu hỏi) để xác định duy nhất lá cờ được chọn.

## Tài liệu tham khảo

- *Transmission de pensée — La magie du binaire*, Inria — Institut national de recherche en sciences et technologies du numérique (hal.science).
