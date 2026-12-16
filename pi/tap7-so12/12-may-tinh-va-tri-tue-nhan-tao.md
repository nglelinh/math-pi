---
layout: pi_article
issue_slug: "tap7-so12"
volume: 7
issue: "12"
year: 2023
slug: "12-may-tinh-va-tri-tue-nhan-tao"
section: "Tìm hiểu Khoa học"
title: "Máy tính và trí tuệ nhân tạo"
author: "Nguyễn Mạnh Toàn (Đại học Osnabrück, CHLB Đức)"
pages: "50–60"
lang: vi
permalink: /pi/tap7-so12/12-may-tinh-va-tri-tue-nhan-tao/
---

Bất chấp lịch sử còn rất ngắn ngủi, máy tính điện tử và **Trí tuệ nhân tạo (AI)** đã làm thay đổi căn bản cách con người nhận thức, học tập và làm việc. Bài viết điểm lại những cột mốc lớn nhất trong hành trình phát triển từ bài kiểm tra Turing năm 1950 tới kỷ nguyên Học sâu và AI tạo sinh ngày nay.

![Bài kiểm tra Turing (1950) và sự khác biệt giữa Lập trình truyền thống với Học máy](/public/pi/tap7-so12/figures/turing-test-va-ml.svg)

## 1. Những hạt giống đầu tiên và Bài kiểm tra Turing (1950)

Từ truyền thuyết cổ đại, tiểu thuyết *Frankenstein* của Mary Shelley hay Người Thiếc trong *Phù thủy xứ Oz* cho tới sự ra đời của máy tính điện tử lập trình được vào thập niên 1940, con người luôn khao khát tạo ra "bộ não điện tử".

Năm 1950, trong công trình kinh điển *Computing Machinery and Intelligence*, nhà toán học Anh **Alan Turing** thay câu hỏi mơ hồ *"Máy móc có thể suy nghĩ không?"* bằng **Trò chơi bắt chước (Bài kiểm tra Turing)**: người thẩm vấn $$C$$ giao tiếp qua bàn phím với máy tính $$A$$ và người phản biện $$B$$ ở các phòng riêng biệt; nếu sau nhiều lượt kiểm tra mà $$C$$ không thể phân biệt đáng tin cậy đâu là máy tính thì cỗ máy được xem là thông minh.

## 2. Sự ra đời của AI và đợt bùng nổ đầu tiên (1952–1974)

- **1952 — Học máy khởi thủy:** Arthur Samuel (IBM) viết chương trình tự học chơi cờ đam trên máy IBM 701, bác bỏ định kiến máy tính chỉ biết làm theo lệnh cố định.
- **1955 — Logic Theorist:** Allen Newell, Herbert Simon và Cliff Shaw chứng minh tự động $$38/52$$ định lý đầu tiên trong *Principia Mathematica* của Whitehead–Russell, khai sinh khái niệm không gian tìm kiếm và suy luận heuristic.
- **Mùa hè 1956 — Hội thảo Dartmouth:** John McCarthy, Marvin Minsky, Claude Shannon và Nathaniel Rochester chính thức đặt tên ngành **Trí tuệ nhân tạo (Artificial Intelligence)**.
- **1957–1965:** Newell & Simon phát triển *General Problem Solver* (GPS, nền móng AI biểu tượng); **Frank Rosenblatt** chế tạo **Perceptron** (1957 — mạng thần kinh nhân tạo đầu tiên, mở đầu chủ nghĩa kết nối); John McCarthy tạo ngôn ngữ **LISP** (1960); Joseph Weizenbaum viết **ELIZA** (1965 — tiền thân của các chatbot trị liệu tâm lý).

## 3. Mùa đông AI lần thứ nhất (1974–1980) và Hệ thống chuyên gia (1980s)

Sự lạc quan thái quá vấp phải ba rào cản lớn: giới hạn phần cứng, sự bùng nổ tổ hợp của các bài toán **NP-đầy đủ** (câu hỏi Thiên niên kỷ $$\text{P} \stackrel{?}{=} \text{NP}$$), độ phức tạp sâu sắc của dịch máy, cùng cuốn sách *Perceptrons* (1969) của Minsky & Papert chỉ ra hạn chế của mạng nơ-ron một lớp. Nguồn tài trợ từ Mỹ và Anh bị cắt giảm, dẫn đến **Mùa đông AI thứ nhất (1974–1980)**.

Thập niên 1980 chứng kiến sự trỗi dậy của **Hệ thống chuyên gia** (Edward Feigenbaum, DENDRAL, MYCIN) dựa trên tập quy tắc `NẾU–THÌ`, cùng dự án Máy tính thế hệ thứ năm trị giá 850 triệu USD của Nhật Bản. Tuy nhiên, chi phí bảo trì khổng lồ, hiệu ứng "hộp đen" khi vượt quá 200 quy tắc và khả năng thiếu thích nghi lại đẩy AI vào **Mùa đông thứ hai (cuối 1980s–1993)**.

## 4. Học máy, Học sâu và Định luật Moore

Năm 1997, **Deep Blue** (IBM) đánh bại nhà vô địch cờ vua thế giới Garry Kasparov nhờ khả năng tính 200 triệu nước cờ mỗi giây. Nhưng bước ngoặt thực sự đến từ việc chuyển dịch từ AI biểu tượng sang **Học máy dựa trên dữ liệu** (nhờ Internet và mô hình thống kê hiện đại):

- **2004 — Cách mạng Học sâu (Deep Learning):** Geoffrey Hinton, Yoshua Bengio và Yann LeCun (Giải Turing 2018) vực dậy mạng thần kinh sâu, giảm một nửa tỉ lệ lỗi nhận dạng giọng nói và hình ảnh.
- **Các cột mốc rực rỡ (2011–2022):** **IBM Watson** vô địch *Jeopardy!* (2011); Apple ra mắt **Siri** (2011); **AlphaGo** (DeepMind, 2016) đánh bại kỳ thủ cờ vây Lee Sedol, tiếp theo là **AlphaZero** (2017); và **AlphaFold** (2020–2022) giải bài toán gấp cấu trúc 3D của gần 200 triệu protein, mở ra kỷ nguyên mới cho y sinh học.
- **Định luật Moore & GPU:** Từ dự đoán của Gordon Moore (1965/1975) về việc mật độ bóng bán dẫn tăng gấp đôi mỗi 2 năm (ổ cứng 5 MB năm 1956 giá trên 50.000 USD so với thẻ nhớ 1 TB năm 2020 chỉ 100 USD) cho tới làn sóng **GPU** từ năm 2010 giúp năng lực tính toán huấn luyện AI tăng gấp đôi chỉ mỗi 6 tháng.

## 5. Tương lai và Luật Amara

Trích dẫn **Luật Amara** (*"Chúng ta thường đánh giá quá cao tác động của công nghệ trong ngắn hạn và đánh giá thấp tác động của nó về lâu dài"*), tác giả nhận định các **mô hình ngôn ngữ lớn (LLM)** và **AI tạo sinh (Generative AI)** đang mở ra những ứng dụng đột phá, nhưng đồng thời đặt ra hàng loạt thách thức cấp bách về deepfake, tấn công đối kháng, tính minh bạch và đạo đức. Khoảng cách từ trí tuệ hẹp hiện tại tới trí tuệ nhân tạo tổng quát (AGI) vẫn còn rất xa và đòi hỏi những đột phá mới từ cả khoa học máy tính, khoa học thần kinh lẫn toán học.
