---
layout: pi_article
issue_slug: "tap8-so01-02"
volume: 8
issue: "1-2"
year: 2024
slug: "day-may-tinh-ngon-ngu-tu-google-translate-den-chatgpt"
section: "Tìm hiểu Khoa học"
title: "Dạy máy tính ngôn ngữ: Từ Google Translate đến ChatGPT"
author: "Nguyễn Mạnh Toàn"
pages: "53–64"
lang: vi
permalink: /pi/tap8-so01-02/day-may-tinh-ngon-ngu-tu-google-translate-den-chatgpt/
---

*Tác giả: Nguyễn Mạnh Toàn (Đại học Osnabrueck, CHLB Đức).*

Ít có sản phẩm công nghệ nào trở thành tâm điểm của sự chú ý và tranh luận trên toàn thế giới như ChatGPT kể từ khi ra mắt vào tháng 11 năm 2022. Chatbot được phát triển bởi OpenAI — một công ty công nghệ của Mỹ có trụ sở tại San Francisco — sử dụng mô hình trí tuệ nhân tạo (AI) được đào tạo để xử lý ngôn ngữ tự nhiên. Chương trình có thể tạo ra những câu trả lời hùng hồn cho nhiều chủ đề khác nhau trong một thời gian rất ngắn.

Tháng 1 năm 1954, một số phóng viên được lựa chọn đã tập trung trong một căn phòng lớn ở Đại học Georgetown, nơi gần như chỉ đặt một chiếc máy tính. IBM 701 nặng gần 10 tấn là một trong những máy tính đầu tiên được phát triển cho mục đích khoa học. Chỉ bản thân điều đó thôi đã đem đến cảm xúc cho nhiều người có mặt. Nhưng thiết bị ngoại cỡ này đã làm được một điều không thể tưởng tượng được: khi các câu ví dụ bằng tiếng Nga được đưa vào, máy in ra bản dịch bằng tiếng Anh. Nhà ngôn ngữ học Leon Dostert, người đứng đầu dự án dịch máy Georgetown, dự đoán trong một cuộc phỏng vấn không lâu sau đó: *"Trong 5, thậm chí có thể chỉ 3 năm nữa, dịch thuật đa ngôn ngữ bằng quy trình điện tử ... có thể sẽ khả thi."*

Bây giờ chúng ta đều biết rằng Dostert đã tính toán sai những 60 năm. Nghiên cứu về dịch máy đã phải trải qua một chặng đường rất dài. Chỉ với sự trỗi dậy gần đây của mạng thần kinh — cuộc cách mạng học sâu — các thuật toán học máy mới trở nên đủ mạnh để chuyển văn bản từ ngôn ngữ này sang ngôn ngữ khác một cách đáng tin cậy.

Nhiều cột mốc quan trọng của AI đạt được trong những năm gần đây, từ các trợ lý ảo như Siri của Apple hay Alexa của Amazon cho đến các thuật toán AI tạo sinh có khả năng tạo ra một hình ảnh hoàn toàn mới chỉ bằng một mô tả ngắn như DALL-E của OpenAI hay Stable Diffusion của StabilityAI, đều dựa vào những tiến bộ trong xử lý ngôn ngữ tự nhiên. Và có lẽ, sự ra đời của ChatGPT một năm về trước đã tạo nên làn sóng lớn nhất.

Chỉ với một câu hỏi ngắn của người dùng, ChatGPT đã có thể nhanh chóng đưa ra một đoạn giới thiệu tương đối đầy đủ về cấu trúc và khả năng của mình:

> *"ChatGPT là một mô hình ngôn ngữ tự nhiên phức tạp được phát triển bởi OpenAI, dựa trên kiến trúc GPT-3.5. 'GPT' là viết tắt của 'Generative Pre-trained Transformer', một mô hình sử dụng kiến trúc Transformer để xử lý và tạo ra văn bản. ChatGPT được đào tạo trên một lượng lớn dữ liệu từ Internet, giúp nó có khả năng hiểu và tạo ra văn bản tự nhiên và linh hoạt.*
>
> *Mục tiêu chính của ChatGPT là tương tác với người dùng thông qua việc trả lời câu hỏi, thực hiện các nhiệm vụ ngôn ngữ tự nhiên và cung cấp thông tin. Nó có thể được sử dụng trong nhiều ứng dụng, bao gồm việc trả lời câu hỏi, tạo ra văn bản sáng tạo, dịch ngôn ngữ, và nhiều tác vụ ngôn ngữ khác..."*

ChatGPT thậm chí còn có thể sáng tạo nội dung như là kể một câu chuyện cười, điều mà ta chưa từng thấy với các chatbot trước kia. Để hiểu lý do tại sao phải mất nhiều thời gian để phát triển các mô hình ngôn ngữ và những thách thức mà các nhà phát triển vẫn đang gặp phải, ta phải hiểu cách thức hoạt động của các chương trình.

## Nhúng từ

Máy tính không hiểu những mặt chữ tự nhiên thông thường như con người mà chỉ hiểu những dãy số. Do vậy, khó khăn lớn đầu tiên, cũng là điểm mấu chốt trong quá trình xử lý ngôn ngữ tự nhiên là: *làm thế nào để đưa văn bản vào máy theo cách có ý nghĩa nhất, có thể để tất cả các kết nối logic đều rõ ràng?* Đây là câu hỏi mà các chuyên gia đã phải vật lộn trong suốt một thời gian dài — và vẫn đang tiếp tục phải vật lộn với nó.

Với hình ảnh, việc này được giải quyết tương đối dễ dàng. Ta có thể xếp các giá trị số của các điểm ảnh (pixel) lại với nhau thành một vectơ (hoặc ma trận) nhiều chiều.

Việc gán cho mỗi từ một con số, ví dụ đánh số các từ trong từ điển theo thứ tự từ $$1$$ đến $$10\,000$$, có thể được máy tính thực hiện dễ dàng. Tuy nhiên, vấn đề không chỉ là gán giá trị số cho nội dung mà chúng ta còn muốn các đối tượng tương tự có biểu diễn toán học không khác biệt nhiều. Với hình ảnh, khi giá trị của một vài điểm ảnh bị thay đổi thì hình ảnh được sửa đổi trông hơi khác một chút và vectơ liên quan cũng vậy. Tuy nhiên, nếu ta thực hiện những thay đổi nhỏ như hoán đổi một chữ cái hay dấu, câu sẽ mang một ý nghĩa hoàn toàn mới. *"Con dê có bộ lông dài"* khác hẳn *"con dế có bộ lông dài"*. Mặc dù *"dê"* và *"dế"* được đánh vần rất giống nhau nhưng chúng khác hẳn nhau về mặt ngữ nghĩa. Trên thực tế, *"ngựa"* có nhiều điểm tương đồng với *"dê"* hơn dù chúng không có chung chữ cái nào. Đó là lý do tại sao những nhà nghiên cứu về xử lý ngôn ngữ tự nhiên cần một bộ mã hóa riêng. Bằng ngôn ngữ toán học, họ cần một ánh xạ vào không gian vectơ liên tục sao cho các từ tương tự về mặt ngữ nghĩa được ánh xạ tới các điểm (vectơ) gần nhau về mặt không gian. Một ánh xạ như vậy được gọi là một **phép nhúng từ** *(Word embedding)*.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so01-02/figures/fig26-word-embedding.svg" alt="Không gian vectơ nhúng từ minh họa quan hệ Vua - Đàn ông + Phụ nữ ≈ Nữ hoàng" loading="lazy"/>
  <figcaption>Minh họa phép nhúng từ trong không gian vectơ: hiệu giữa các vectơ phản ánh quan hệ ngữ nghĩa.</figcaption>
</figure>

Nhưng làm thế nào để xác định khi nào hai từ giống nhau? Theo *"giả thuyết phân phối"* của Zellig Harris thì những từ tương tự về mặt ý nghĩa sẽ xuất hiện trong những ngữ cảnh giống nhau. *Dê* và *ngựa* thường xuất hiện liên quan đến các từ như *gia súc, chăn nuôi, thức ăn*, v.v. nên gần nghĩa, do đó sẽ được gán cho các vectơ gần nhau trong khi *dê* và *dế* có thể có khoảng cách xa hơn.

Trong một số phép nhúng từ, mối quan hệ ngữ nghĩa giữa các nhóm từ có thể được tìm thấy qua những phép toán cơ bản. Chẳng hạn trong **Word2Vec** *(một nhóm các thuật toán được phát triển bởi Google vào năm 2013 nhằm tìm biểu diễn nhúng từ từ các bộ dữ liệu lớn)*, hiệu của vectơ *"vua"* và vectơ *"đàn ông"* xấp xỉ hiệu của vectơ *"nữ hoàng"* và vectơ *"phụ nữ"*, thể hiện sự tương tự *"vua đối với nữ hoàng cũng như đàn ông đối với đàn bà"*.

Sau khi đã tìm được phép nhúng từ phù hợp, ta sẽ biết những từ nào có thể được kết nối với nhau cũng như cách sử dụng chúng để tạo thành các câu có ý nghĩa. Do đó, cách biểu diễn thích hợp là phần quan trọng nhất của các mô hình ngôn ngữ. Để tìm ra phép nhúng từ phù hợp, **học máy** đã được sử dụng. Mặc dù học máy bao gồm nhiều phương pháp khác nhau, nhưng các kỹ thuật phổ biến nhất hiện nay đều dựa trên **mạng thần kinh**.

## Mạng thần kinh

Với ý tưởng được hình thành từ những năm 1940 và phát triển cho đến ngày nay, mạng thần kinh là một thuật toán có cấu trúc dựa trên bộ não con người. Chúng bao gồm các đơn vị tính toán — các *nơ-ron* — được xếp thành nhiều lớp và các kết nối giữa chúng. Mỗi kết nối được gán cho một trọng số $$w$$ phù hợp thể hiện độ mạnh của liên kết. Mỗi nơ-ron nhận đầu vào từ các nơ-ron khác thông qua các kết nối, thực hiện một phép toán đơn giản trên các đầu vào đó và chuyển kết quả đến các nơ-ron khác ở lớp tiếp theo. Như vậy, một mạng thần kinh là một hàm toán học chuyển các biến đầu vào sang các biến đầu ra.

Mạng thần kinh xử lý các giá trị đầu vào như thế nào? Với các chương trình truyền thống, lập trình viên sẽ đưa ra chỉ dẫn rõ ràng, chẳng hạn nếu nơ-ron $$A$$ ở lớp 2 nhận được tín hiệu $$0{,}6$$ thì chuyển đổi thành $$0{,}7$$. Với học máy, chương trình sẽ tự tìm ra cài đặt phù hợp nhất để hoàn thành nhiệm vụ. Chẳng hạn, nếu muốn mạng thần kinh nhận dạng một con vật cụ thể như *"chó"* hoặc *"mèo"* trong hình ảnh, ta có thể sử dụng **học có giám sát** bằng cách cung cấp cho mạng nhiều ví dụ mẫu. Các giá trị điểm ảnh sẽ được chuyển đến lớp đầu vào để thuật toán đưa ra kết quả dự đoán. Kết quả này sẽ được so sánh với đáp án, tức nhãn của ảnh. Khi đưa ra kết luận sai, chương trình sẽ điều chỉnh trọng số *(các giá trị số có thể điều chỉnh trong quá trình đào tạo được gọi là tham số của chương trình)* của các kết nối liên quan để kết quả đầu ra sẽ chính xác hơn trong tương lai.

Mạng thần kinh cũng có thể được sử dụng cho **học không giám sát** mà ở đó các tập dữ liệu không được gắn nhãn. Chẳng hạn, ta lấy câu *"Tạp chí Pi trực thuộc Hội Toán học Việt Nam"* và chỉ chuyển một phần, ví dụ *"Tạp chí Pi trực thuộc..."*, cho mạng thần kinh và để thuật toán dự đoán từ tiếp theo. Khi bắt đầu được đào tạo, hệ thống có thể tạo ra dự đoán không phù hợp, rồi điều chỉnh các tham số bên trong để cải thiện dần dần. Sau khi được huấn luyện, các trọng số phù hợp sẽ được xác định và mạng thần kinh có thể được sử dụng để thực hiện phép nhúng từ.

Với các hệ thống xử lý ngôn ngữ tự nhiên như tạo hoặc dịch văn bản hiện nay, hai mạng thần kinh thường được sử dụng là **bộ mã hóa** *(Encoder)* và **bộ giải mã** *(Decoder)*. Bộ mã hóa lấy dữ liệu đầu vào (đã qua phép nhúng từ) và chuyển đổi nó thành dạng biểu diễn trừu tượng hơn nhằm nắm bắt các thuộc tính ngữ nghĩa của văn bản (nhúng từ theo ngữ cảnh). Bộ giải mã tạo ra đầu ra từ dữ liệu đã được mã hóa như là một bản dịch hay sự hoàn thành thích hợp nhất cho đầu vào.

## Mạng hồi quy

Không chỉ có nhiều thuật toán học máy khác nhau mà còn có nhiều loại mạng thần kinh với cấu trúc khác nhau, chẳng hạn mạng thần kinh truyền tiếp *(Feedforward Neural Network)*, mạng tích chập *(Convolutional Neural Network)* và mạng hồi quy *(Recurrent Neural Network — RNN)*.

- **Mạng thần kinh truyền tiếp** là dạng đơn giản và phổ biến nhất, trong đó thông tin được truyền theo một chiều từ đầu vào đến đầu ra. Các nhà toán học đã chứng minh rằng mọi hàm liên tục $$f : K \to \mathbb{R}$$ với $$K \subset \mathbb{R}^d$$ là tập compact đều có thể được xấp xỉ bởi một mạng truyền tiếp với độ chính xác tùy ý.
- **Mạng tích chập** là một dạng đặc biệt của mạng truyền tiếp, thường được sử dụng trong xử lý hình ảnh. Các lớp nơ-ron riêng lẻ hoạt động giống như bộ lọc giúp nhận diện đối tượng trong hình ảnh.
- **Mạng thần kinh hồi quy** chứa các vòng lặp, nơi các nơ-ron của một lớp có thể được kết nối không chỉ với các lớp tiếp theo mà còn với các nơ-ron cùng lớp hoặc các lớp trước đó. Cấu trúc này cho phép thông tin truyền từ bước này sang bước khác, khiến chúng trở nên lý tưởng để mô hình hóa dữ liệu tuần tự như văn bản.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so01-02/figures/fig27-rnn-seq2seq.svg" alt="Kiến trúc Mã hóa - Giải mã dùng mạng hồi quy RNN" loading="lazy"/>
  <figcaption>Kiến trúc Bộ mã hóa – Bộ giải mã bằng mạng hồi quy (RNN): mỗi trạng thái ẩn truyền ngữ cảnh sang bước tiếp theo.</figcaption>
</figure>

Với một mạng hồi quy đã được huấn luyện trước, thuật toán lặp lại các tính toán tuần tự dọc theo vị trí của chuỗi đầu vào và đầu ra. Trước tiên, mạng xử lý từ đầu tiên rồi lưu trữ trạng thái của các lớp bên trong dưới dạng một vectơ (gọi là *vectơ trong* hay *trạng thái ẩn*). Sau đó, mạng hồi quy xử lý từ thứ hai cùng với vectơ trong đã được tính toán trước đó, cập nhật vectơ trong, rồi tiếp tục với từ thứ ba, v.v. Khi đầu vào kết thúc, bộ mã hóa gửi vectơ ngữ cảnh này đến bộ giải mã để tạo đầu ra.

Các chương trình dịch máy truyền thống như Google Translate trước đây đều hoạt động dựa trên mạng thần kinh hồi quy. Tuy nhiên, các hệ thống này có hai hạn chế lớn:

1. **Khó xử lý văn bản dài:** thông tin được lưu trữ trong vectơ trong cuối cùng sẽ bị mất dần sau nhiều lần cập nhật. Chẳng hạn, với đoạn *"Tôi sinh ra ở Việt Nam... Trong một làng chài nhỏ ven biển... Vì thế tôi nói tiếng \_\_\_"*, mạng hồi quy sẽ gặp vấn đề để hoàn thành câu vì thông tin liên quan (*sinh ra ở Việt Nam*) nằm ở rất xa khoảng trống.
2. **Không thể tính toán song song:** bản chất tuần tự vốn có của mạng hồi quy ngăn cản việc thực hiện các tính toán đồng thời, khiến quá trình đào tạo tốn rất nhiều thời gian.

## Transformer

Năm 2017, một bước ngoặt lớn đã đến khi nhóm các nhà khoa học tại Google Brain xuất bản công trình *Attention Is All You Need* *(Sự chú ý là tất cả những gì bạn cần)*. Các tác giả tập trung vào một tính năng đặc biệt trong cách thức hoạt động của bộ não chúng ta: **sự chú ý**. Con người không chú ý đến mọi tín hiệu từ xung quanh mà chỉ tập trung sự chú ý vào những điều quan trọng đối với mình. Các mạng **Transformer** áp dụng cơ chế này — và điều đó khiến chúng trở nên ưu việt hơn hẳn.

Không giống như các mạng hồi quy, Transformer xử lý toàn bộ đầu vào cùng một lúc nhằm liên kết tất cả nội dung với nhau. Trước tiên Transformer thực hiện phép nhúng từ, rồi sử dụng **cơ chế tự chú ý** *(Self-Attention)* để so sánh từng từ với tất cả các từ khác và tính toán mức độ liên quan giữa chúng.

Chẳng hạn, ta đưa câu *"Pi thú vị và tôi thích đọc nó"* cho thuật toán. Từ quan điểm toán học, thuật toán tính *hệ số chú ý* giữa các cặp từ sử dụng tích vô hướng của các vectơ biểu diễn. Tích vô hướng đóng vai trò như thước đo mức độ tương tự của hai vectơ, do đó phản ánh mức độ liên quan chặt chẽ giữa các từ. Sau đó chương trình cập nhật vectơ biểu diễn của *"Pi"* như tổng có trọng số của tất cả các vectơ nhúng trong văn bản sử dụng các hệ số chú ý:

$$\vec{v}_1' = a_1 \vec{v}_1 + a_2 \vec{v}_2 + a_3 \vec{v}_3 + \dots$$

Do vectơ *"Pi"* liên quan mật thiết với *"nó"* và *"thú vị"*, biểu diễn mới của *"Pi"* sẽ mang thêm ngữ cảnh từ những từ đó. Quá trình này được lặp lại cho tất cả các từ trong câu.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so01-02/figures/fig28-transformer-attention.svg" alt="Minh họa cơ chế Tự chú ý (Self-Attention) trong Transformer" loading="lazy"/>
  <figcaption>Cơ chế tự chú ý giúp Transformer kết nối trực tiếp các từ liên quan bất kể khoảng cách giữa chúng.</figcaption>
</figure>

Khác với cách xử lý tuần tự của mạng hồi quy, cơ chế chú ý không tự nhận biết được vị trí tương đối của các từ trong văn bản *(điều này rất cần thiết vì cùng một từ nhưng ở các vị trí khác nhau sẽ đem đến ngữ cảnh khác nhau, chẳng hạn "tôi thích bạn" khác với "bạn thích tôi")*. Do đó, nhúng từ được kết hợp với **mã hóa vị trí** nhằm đưa thông tin vị trí vào vectơ của từng từ.

Transformer ban đầu được phát triển cho dịch văn bản và dựa trên kiến trúc mã hóa – giải mã:

- **Bộ mã hóa** gồm nhiều lớp mã hóa, mỗi lớp gồm hai lớp con: một lớp tự chú ý và một mạng thần kinh truyền tiếp.
- **Bộ giải mã** gồm nhiều lớp giải mã, mỗi lớp gồm ba lớp con: lớp tự chú ý bị che *(masked self-attention)* — chỉ cho phép chú ý đến các đầu ra trước đó nhằm tránh gian lận khi đào tạo, cơ chế chú ý mã hóa – giải mã *(encoder–decoder attention)*, và một mạng thần kinh truyền tiếp.

Với Transformer, các tác vụ có thể được thực hiện **song song**, giúp xử lý dữ liệu nhanh hơn nhiều so với mạng hồi quy. Với độ chính xác và hiệu quả vượt trội, Transformer đã nhanh chóng trở thành công nghệ nền tảng của AI hiện đại.

## Từ dịch máy đến mô hình ngôn ngữ

Các mô hình ngôn ngữ như **GPT** *(Generative Pre-trained Transformer)* của OpenAI hay **BERT** *(Bidirectional Encoder Representations from Transformers)* của Google đều sử dụng Transformer để xử lý văn bản. Tuy nhiên, chúng không dùng trọn vẹn cấu trúc mã hóa – giải mã mà thường chỉ sử dụng một trong hai: các phiên bản GPT chỉ gồm nhiều bộ giải mã nối tiếp nhau (*decoder-only*), trong khi BERT chỉ gồm các bộ mã hóa (*encoder-only*).

Cơ sở cho cách tiếp cận này đến từ công trình *Generating Wikipedia by Summarizing Long Sequences* xuất bản năm 2018 bởi Google Brain, chỉ ra rằng ta không cần bộ mã hóa để tạo ra những văn bản có ý nghĩa. Kiến trúc chỉ có bộ giải mã dùng cơ chế chú ý bị che để dự đoán từ tiếp theo trong câu.

Thử tưởng tượng ta cung cấp cho Transformer đầu vào *"Pi là một"*. Sau khi qua các lớp giải mã, mô hình đưa ra một phân bố xác suất trên toàn bộ từ vựng và chọn từ phù hợp nhất, chẳng hạn *"tạp"*. Đầu ra này được nối vào đầu vào thành *"Pi là một tạp"* để tiếp tục dự đoán *"chí"*, và cứ thế cho đến khi nhận được câu hoàn chỉnh: *"Pi là một tạp chí Toán học hàng tháng dành cho học sinh, sinh viên và được xuất bản bởi Hội Toán học Việt Nam."*

Loại bỏ bộ mã hóa giúp các mô hình trở nên đơn giản, nhanh, hiệu quả và có thể đào tạo trên lượng lớn dữ liệu không cần gắn nhãn.

## Mô hình to nhanh chóng

Vào tháng 6 năm 2018, OpenAI giới thiệu **GPT-1**, gồm 12 lớp giải mã với $$117$$ triệu tham số, được đào tạo trên $$4{,}5\text{ GB}$$ sách chưa xuất bản.

Tám tháng sau, vào tháng 2 năm 2019, **GPT-2** ra mắt với lượng tham số và dữ liệu tăng gấp 10 lần ($$40\text{ GB}$$ văn bản thu thập từ các liên kết phổ biến trên Reddit). Ban đầu OpenAI hạn chế công bố đầy đủ do lo ngại bị lạm dụng tạo tin giả, nhưng sau khi hai sinh viên Đại học Brown là Aaron Gokaslan và Vanya Cohen tái tạo lại GPT-2 vào tháng 8 năm 2019 (với chi phí tính toán khoảng $$50\,000$$ USD), OpenAI đã phát hành đầy đủ ba tháng sau đó.

Tháng 6 năm 2020, **GPT-3** được phát hành với 96 lớp giải mã, $$175$$ tỷ tham số và khoảng $$570\text{ GB}$$ văn bản huấn luyện. Điều đáng ngạc nhiên là những nhảy vọt về năng lực (trả lời câu hỏi, tóm tắt, lập trình, dịch thuật) đến chủ yếu từ việc mở rộng quy mô dữ liệu và tham số trong khi nguyên tắc kỹ thuật cơ bản không đổi.

Đến tháng 3 năm 2023, **GPT-4** ra mắt với khả năng tiếp nhận cả văn bản lẫn hình ảnh; theo nhiều ước tính, mô hình có khoảng $$1{,}76$$ nghìn tỷ tham số.

## Phản hồi từ người dùng

Ở giai đoạn **tiền huấn luyện** *(pre-training)*, mô hình nắm bắt cấu trúc thống kê của ngôn ngữ nhưng vẫn có thể tạo ra văn bản sai lệch hoặc không làm đúng theo yêu cầu của người dùng — vì nó chỉ được dạy dự đoán từ tiếp theo. Nhằm khắc phục điều này, các nhà phát triển tại OpenAI cải tiến mô hình thông qua **học tăng cường từ phản hồi của con người** *(Reinforcement Learning from Human Feedback — RLHF)* gồm ba bước:

1. **Tinh chỉnh có giám sát (SFT):** thuê chuyên gia viết các cặp lời nhắc – phản hồi mẫu để tinh chỉnh mô hình.
2. **Xây dựng mô hình phần thưởng:** với mỗi lời nhắc, người thử nghiệm xếp hạng nhiều phản hồi của mô hình từ tốt nhất đến tệ nhất để huấn luyện một mô hình phần thưởng.
3. **Tối ưu hóa bằng học tăng cường:** GPT tạo phản hồi, mô hình phần thưởng chấm điểm, và GPT cập nhật tham số nội bộ để tối đa hóa phần thưởng.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so01-02/figures/fig29-rlhf-chatgpt.svg" alt="Ba giai đoạn huấn luyện ChatGPT: Tiền huấn luyện, SFT và RLHF" loading="lazy"/>
  <figcaption>Ba giai đoạn huấn luyện biến một mô hình GPT nền tảng thành trợ lý hội thoại như ChatGPT.</figcaption>
</figure>

Kết quả đáng kinh ngạc là phiên bản InstructGPT chỉ có $$1{,}3$$ tỷ tham số nhưng lại được người dùng ưa thích hơn cả GPT-3 với $$175$$ tỷ tham số. Thành quả trực tiếp của hướng đi này là sự ra đời của ChatGPT vào cuối năm 2022.

Dù rất ấn tượng, ChatGPT vẫn có những hạn chế lớn: tri thức bị giới hạn theo thời điểm thu thập dữ liệu huấn luyện (cuối năm 2021 đối với bản đầu tiên) và hiện tượng *ảo giác* (bịa ra câu trả lời nghe có vẻ thuyết phục thay vì nói *"Tôi không biết"*). Tuy nhiên, nhờ phản hồi liên tục từ người dùng, các bản cập nhật đã cải thiện đáng kể khả năng suy luận toán học — chẳng hạn giải chính xác bài toán kinh điển *"Cây vợt và quả bóng giá tổng cộng $$1{,}10$$ euro, cây vợt đắt hơn quả bóng $$1$$ euro; hỏi quả bóng giá bao nhiêu?"* bằng phương trình $$2x + 1 = 1{,}10 \Rightarrow x = 0{,}05$$ euro thay vì mắc bẫy trả lời $$0{,}10$$ euro như trước.

## Triển vọng và thách thức

Đầu năm 2023, Microsoft đầu tư $$10$$ tỷ USD vào OpenAI; Google và Meta cũng liên tiếp phát triển các mô hình ngôn ngữ lớn của riêng mình. Không chỉ dừng lại ở dịch thuật hay trò chuyện, các mô hình ngôn ngữ lớn đang được ứng dụng trong an ninh mạng, giáo dục, nghiên cứu khoa học và cả toán học: trong công trình công bố trên tạp chí *Nature* ngày 14/12/2023, các nhà khoa học tại Google DeepMind đã dùng hệ thống **FunSearch** dựa trên mô hình ngôn ngữ lớn để khám phá lời giải mới cho một bài toán tổ hợp nổi tiếng.

Bên cạnh triển vọng to lớn, công nghệ này cũng đặt ra những thách thức không nhỏ:

- **Bảo mật và quyền riêng tư:** nhu cầu dữ liệu huấn luyện khổng lồ kéo theo lo ngại về bảo vệ dữ liệu cá nhân và chủ quyền dữ liệu của các quốc gia, tổ chức.
- **Tác động môi trường:** theo nghiên cứu của Đại học Massachusetts, việc đào tạo mô hình BERT trên GPU tạo ra lượng khí thải tương đương một chuyến bay xuyên Mỹ; Google cho biết việc đào tạo mô hình PaLM tiêu thụ lượng điện tương đương $$300$$ hộ gia đình ở Mỹ trong một năm.
- **Chi phí cơ sở hạ tầng đắt đỏ:** chi phí GPU tiền huấn luyện GPT-3 ước tính khoảng $$4$$ triệu USD, còn theo Sam Altman (CEO của OpenAI), chi phí đào tạo các mô hình nền tảng mới hiện không dưới $$100$$ triệu USD và có thể sớm vượt mốc $$1$$ tỷ USD trong vài năm tới.

## Tài liệu tham khảo

1. Vaswani, A. et al. *Attention Is All You Need*. Advances in Neural Information Processing Systems (2017).
2. Liu, P. et al. *Generating Wikipedia by Summarizing Long Sequences*. International Conference on Learning Representations (2018).
3. Ouyang, L. et al. *Training language models to follow instructions with human feedback*. arXiv:2203.02155 (2022).
4. Romera-Paredes, B. et al. *Mathematical discoveries from program search with large language models*. Nature (2023).
