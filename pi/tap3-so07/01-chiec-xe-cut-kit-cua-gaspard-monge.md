---
layout: pi_article
issue_slug: "tap3-so07"
volume: 3
issue: 7
year: 2019
slug: "01-chiec-xe-cut-kit-cua-gaspard-monge"
section: "Toán học và Đời sống"
title: "Chiếc xe cút kít của Gaspard Monge hay lý thuyết vận chuyển tối ưu"
author: "Y. Brenier"
pages: "1–7"
lang: vi
permalink: /pi/tap3-so07/01-chiec-xe-cut-kit-cua-gaspard-monge/
---

Được sinh ra từ một bài toán cụ thể — làm thế nào để vận chuyển tốt nhất một đống cát — *lý thuyết vận chuyển tối ưu* là một công cụ có nhiều ứng dụng trong toán học (từ hình học cho đến giải tích hàm) cũng như trong các lĩnh vực khác, chẳng hạn như quản lý tài nguyên.

## Giới thiệu bài toán

Ngay từ thế kỷ thứ 18, nhà toán học Pháp Gaspard Monge, trong công trình *"Mémoire sur la théorie des déblais et des remblais"* (tạm dịch: *Báo cáo lý thuyết về việc đào và lấp cát*), đã nghiên cứu một trong những bài toán cụ thể nhất (cách vận chuyển tốt nhất một đống cát) và giải quyết nó bằng cách áp dụng một phương pháp chặt chẽ về toán học, mà ngày nay ta gọi là *tối ưu*. Bài toán này là một trong những ví dụ đầu tiên của *Vận trù học*, lĩnh vực toán học quan tâm đến các phương pháp để xử lý một cách hiệu quả những bài toán tổ hợp và ngày nay vẫn còn là một lý thuyết rất sôi động.

Làm thế nào mà bài toán này (mà ta có thể gọi là "xe cút kít của Monge", với mục đích là vận chuyển cát) có thể được coi là một bài toán tổ hợp? Ta có một đống cát, gồm nhiều phần nhỏ (một phần là một hạt cát hay một nắm cát), và một hố đất cần phải lấp, có thể tích bằng với thể tích của đống cát. Câu hỏi đặt ra là: *cần phải chuyển mỗi phần đến đâu sao cho tổng các quãng đường vận chuyển là nhỏ nhất có thể?*

## Một số ứng dụng đa dạng

Bài toán vận chuyển đã được xem xét lại trong những năm 1940 bởi Leonid Kantorovich (một trong những nhà toán học được trao giải Nobel về kinh tế) khi ông quan tâm đến vấn đề phân bổ tối ưu các tài nguyên. Chẳng hạn, cho trước một số mỏ khai thác quặng kim loại và một số nhà máy luyện kim, ta có thể tìm cách xác định mỏ nào cung cấp quặng cho nhà máy nào để giảm thiểu các chi phí liên quan đến việc vận chuyển quặng: bài toán này cũng chính là bài toán đống cát ban đầu. Rất nhiều bài toán khác (xếp hàng, quản lý kho hàng,...) cũng nằm trong lĩnh vực này.

## Vận chuyển một đám mây các điểm

Điểm mấu chốt của lý thuyết này có lẽ là khái niệm về *đường trắc địa*, từ dùng để chỉ con đường ngắn nhất giữa hai điểm. Trong mặt phẳng, đường đi tốt nhất giữa hai điểm là đoạn thẳng nối chúng; trên một mặt cầu (như Trái Đất), đường ngắn nhất là các cung của đường tròn lớn (đường xích đạo, các đường kinh tuyến).

Trước tiên, ta xét một ví dụ: trường hợp một đám mây hữu hạn tạo thành từ bốn điểm trong mặt phẳng: tại thời điểm ban đầu là $$A_1, A_2, A_3, A_4$$ và tại thời điểm cuối cùng là $$B_1, B_2, B_3, B_4$$.

![Vận chuyển bốn điểm: lời giải không tối ưu và lời giải tối ưu](/public/pi/tap3-so07/figures/monge-optimal-transport.svg)

Mỗi cách sắp xếp là một song ánh $$\sigma$$ cho tương ứng mỗi điểm $$A_i$$ với một điểm $$B_{\sigma(i)}$$. Tổng số cách sắp xếp của $$N$$ điểm là $$N!$$ (với $$N = 4$$ thì $$4! = 24$$, nhưng với $$N = 15$$ đã lớn hơn 1.300 tỉ!). Để tìm lời giải tối ưu cho bài toán với rất nhiều điểm, cần chuyển từ bài toán *rời rạc* sang bài toán *liên tục*.

## Vận chuyển tối ưu một đám mây liên tục

Giới hạn liên tục cho phép đưa vào sức mạnh của phép tính vi phân và tích phân (các tổng được thay bằng các tích phân). Trạng thái ban đầu và trạng thái cuối được mô tả bởi hai hàm mật độ xác suất $$\alpha(X)$$ và $$\beta(X)$$ có giá trị dương và tích phân trên toàn không gian bằng $$1$$. Khi diễn đạt việc hàm vận chuyển $$T$$ chuyển mật độ $$\alpha$$ thành $$\beta$$, ta thu được các phương trình vi phân (trong không gian nhiều chiều là phương trình Monge–Ampère liên quan đến định thức ma trận đạo hàm bậc hai của hàm thế $$\Phi$$). Phương trình này chấp nhận nghiệm duy nhất $$\Phi$$ và cho phép tìm được hàm vận chuyển $$T$$. Thật nghịch lý rằng, bằng cách "phức tạp hóa" (chuyển từ rời rạc sang liên tục), chúng ta lại có thể giải quyết được bài toán!

## Một ứng dụng bất ngờ: biến đổi các bức ảnh

Vào những năm 2000, nhóm của Jean-Michel Morel tại Trường Sư phạm Cachan (ENS Cachan) đã ứng dụng vận chuyển tối ưu để khôi phục và biến đổi màu sắc các bức ảnh số. Mỗi điểm ảnh có một bộ ba tỉ lệ màu (đỏ, lục, lam), tạo thành một "đám mây điểm" trong không gian màu. Bằng cách tìm phép vận chuyển tối ưu giữa đám mây màu của hai bức ảnh, ta có thể tô lại màu của một bức họa bằng gam màu của một bức họa khác, hoặc thậm chí xóa bỏ các chi tiết không mong muốn (như các nan sắt trước một con vẹt trong lồng).

## Một ứng dụng... vào chính toán học!

Trong những năm 1990, vận chuyển tối ưu trở thành một công cụ mạnh mẽ để chứng minh nhiều bất đẳng thức trong hình học và giải tích hàm — chẳng hạn chứng minh bất đẳng thức đẳng chu: trong tất cả các miền phẳng $$F$$ có cùng diện tích với hình tròn $$C$$, chu vi của $$F$$ luôn lớn hơn hoặc bằng chu vi của $$C$$; tương tự trong không gian, hình cầu là hình có diện tích bề mặt nhỏ nhất bao bọc một thể tích cho trước.

## Thay cho lời kết

Vòng xoay hai thế kỷ đã khép lại: từ chiếc xe cút kít của Gaspard Monge thế kỷ 18, qua phương pháp phân bổ tài nguyên của Kantorovich, đến lý thuyết vận chuyển tối ưu hiện đại, toán thuần túy và toán ứng dụng luôn đối thoại với nhau, cho thấy chỉ bằng cách "thay đổi cách nhìn" (từ rời rạc sang liên tục), một vấn đề phức tạp có thể có lời giải không ngờ tới.
