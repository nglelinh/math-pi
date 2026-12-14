---
layout: pi_article
issue_slug: "tap3-so11"
volume: 3
issue: 11
year: 2019
slug: "tro-choi-noi-nam-va-mot-ky-luc-kinh-ngac"
section: "Quán Toán"
title: "Trò chơi Nối Năm và một kỷ lục kinh ngạc"
author: "Ngọc Diệp"
pages: "11–14"
lang: vi
permalink: /pi/tap3-so11/tro-choi-noi-nam-va-mot-ky-luc-kinh-ngac/
---

*Hà Nội*

Trò chơi **Nối Năm** (tiếng Anh: *Join Five*, *Cross 'n' Lines*, *Line Game*, hoặc *Morpion Solitaire*) là một trò chơi một người với luật chơi vô cùng đơn giản, chỉ cần giấy kẻ ô vuông và bút chì.

---

## Luật chơi

Trò chơi bắt đầu với cấu hình gồm **$$36$$ điểm** được đánh dấu sẵn tạo thành hình chữ thập trên lưới ô vuông. Ở mỗi lượt, người chơi kẻ một đoạn thẳng nối đúng **$$5$$ điểm** liên tiếp của lưới ô vuông sao cho:
1. Đoạn thẳng nằm dọc theo đường kẻ ngang, dọc hoặc đường chéo tạo góc $$45^\circ$$ với đường kẻ lưới.
2. Đúng **$$1$$** trong $$5$$ điểm của đoạn thẳng là điểm mới được đánh dấu ($$4$$ điểm còn lại đã có trước đó).
3. Đoạn thẳng mới không được chồng (trùng đoạn) lên bất kỳ đoạn thẳng nào đã kẻ trước đó (nhưng có thể có đầu mút nằm trên các đoạn đã kẻ).

Trò chơi kết thúc khi không thể kẻ thêm đoạn thẳng hợp lệ nào nữa. **Điểm số** chính là tổng số lượt đi thực hiện được.

![Cấu hình ban đầu 36 điểm — Trò chơi Nối Năm](/public/pi/tap3-so11/figures/join-five-initial-cross.svg)

---

## Kỷ lục kỳ diệu bằng tay của Charles-Henri Bruneau

Có nguồn gốc từ Bắc Âu, trò chơi Nối Năm trở nên thịnh hành tại Pháp vào thập niên 1970 nhờ tạp chí *Science et Vie*:
- Năm 1974, độc giả Millington (Anh) đạt **$$149$$ điểm**.
- Các độc giả tiếp theo nâng kỷ lục lên $$152, 162, 163, 164$$ điểm.
- Tháng 1/1976, sinh viên 23 tuổi **Charles-Henri Bruneau** (sau này là Giáo sư Toán tại ĐH Tổng hợp Bordeaux 1) gửi tới *Science et Vie* tờ giấy kẻ ô li ghi lại ván chơi đạt **$$170$$ điểm** (đăng trên số tháng 4/1976).

Điều kinh ngạc là kỷ lục bằng tay $$170$$ điểm của Bruneau đứng vững suốt gần **35 năm**, bất chấp sự phát triển của máy tính cá nhân!

---

## Thách thức đối với máy tính và độ phức tạp toán học

Tương tự cờ vây, Nối Năm có không gian nước đi rất lớn và tính hỗn loạn cao (thêm một điểm làm thay đổi cấu trúc toàn bàn). Phải mất nhiều thập kỷ máy tính mới tiệm cận kỷ lục của con người:
- **1995:** Hughes Juillé đạt $$117$$ điểm (sau nâng lên $$122$$ năm 1999).
- **2003:** Pascal Zimmer đạt $$143$$ điểm.
- **2007–2010:** Tristan Cazenave đạt $$144$$ điểm; Haruhiko Akiyama (ĐH Tokyo) nâng lên $$145$$ rồi $$146$$ điểm (tháng 2/2010) — vẫn thua kỷ lục năm 1974 của Millington.

Về mặt toán học, sau khi Sibilla chạy ngẫu nhiên $$1$$ tỷ ván và chỉ đạt tối đa $$102$$ điểm, nhóm nghiên cứu của **Erik Demaine** (MIT) và **ĐH Tổng hợp Bruxelles** (2006) đã chứng minh bài toán tìm nước đi tối ưu thuộc lớp **NP-khó** (*không đa thức*), đồng thời chứng minh một ván chơi luôn hữu hạn với cận trên không quá **$$704$$** điểm (sau đó Flammenkamp thu hẹp cận trên xuống **$$324$$** điểm).

---

## Phương pháp Monte-Carlo và kỷ lục hiện tại

Mùa hè năm 2010, chuyên gia **Chris Rosin** (Parity Computing, California) sử dụng thuật toán tìm kiếm trên cây theo **phương pháp Monte-Carlo thích ứng** (lựa chọn nhánh ngẫu nhiên theo luật động thay đổi dần về phía lá của cây) và đạt **$$172$$ điểm**, phá vỡ kỷ lục 34 năm của Bruneau. Sau các cải tiến tiếp theo, Chris Rosin thiết lập kỷ lục **$$178$$ điểm**.

## Tài liệu tham khảo

- Boyer, C. (2011). *Morpion solitaire : nouveau record en 178 coups*, Pour la Science.
- Demaine, E. D., Demaine, M. L., Langerman, A., & Langerman, S. *Morpion solitaire*.
- Mashaal, M. (2010). *Morpion solitaire : le record est enfin battu*, Science et Vie.
