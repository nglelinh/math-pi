---
layout: pi_article
issue_slug: "tap1-so07"
volume: 1
issue: 7
year: 2017
slug: "12-hoc-lap-trinh-scratch-bai-1"
section: "Toán của Bi"
title: "Học lập trình Scratch (Bài 1)"
author: "Bùi Việt Hà"
pages: "57–62"
lang: vi
permalink: /pi/tap1-so07/12-hoc-lap-trinh-scratch-bai-1/
---

Giáo dục Tin học từ bậc Tiểu học đang là xu thế mới trên thế giới. **Scratch** là môi trường lập trình trực quan bằng thao tác **kéo thả** khối lệnh, hoàn toàn miễn phí, hỗ trợ âm thanh, hình ảnh sinh động, rất phù hợp cho học sinh từ 6 đến 14 tuổi làm quen với tư duy máy tính.

## Bài 1. Con vật biết nói chuyện

### Mục tiêu bài học
- Biết nhân vật (Sprite) là gì trên sân khấu Scratch.
- Biết cách cho nhân vật di chuyển, hiện chữ nói chuyện và phát âm thanh thu âm trực tiếp.
- Hiểu chương trình máy tính là một dãy các lệnh có thứ tự.

### 1. Làm quen với giao diện Scratch
Mở Scratch Offline Editor hoặc truy cập `https://scratch.mit.edu/projects/editor/`. Giao diện chính gồm 4 khu vực:
1. **Khu vực sân khấu (Stage):** Nơi hiển thị nhân vật (mặc định là chú Mèo), nút phóng to sân khấu, nút cờ xanh chạy chương trình và nút đỏ dừng chương trình.
2. **Khu vực lập trình (Scripts Area):** Nơi kéo thả và ghép các khối lệnh điều khiển nhân vật.
3. **Khu vực chọn lệnh (Blocks Palette):** Chứa các nhóm lệnh như *Motion*, *Looks*, *Sound*, *Events*, *Control*...
4. **Khu vực nhân vật và nền (Sprites & Backdrop):** Nơi quản lý và thêm mới nhân vật hoặc hình nền sân khấu.

![Giao diện Scratch 2.0 gồm 4 khu vực và chương trình mẫu cho Mèo con](/public/pi/tap1-so07/figures/scratch-interface-blocks.svg)

### 2. Điều khiển nhân vật chuyển động
1. Nháy chọn nhóm lệnh **Motion** (màu xanh dương).
2. Kéo thả lệnh `move 10 steps` vào cửa sổ lập trình và sửa `10` thành `200`.
3. Kéo thả tiếp lệnh `turn 15 degrees` gắn sát xuống dưới lệnh trên, sửa `15` thành `45`.
4. Chọn nhóm lệnh **Events**, kéo khối `when <cờ xanh> clicked` ghép lên trên cùng để hoàn thiện kịch bản chạy khi bấm cờ xanh.

### 3. Nhân vật "nói" chữ và phát âm thanh
- **Hiện bong bóng thoại:** Vào nhóm **Looks**, kéo lệnh `say Hello!` chèn vào dưới `when <cờ xanh> clicked` và sửa nội dung thành `"Chào các bạn, tôi là Mèo con đây."`.
- **Thu âm và phát tiếng nói thật:**
  1. Chọn thẻ **Sounds**, nháy biểu tượng micro để thu âm câu *"Xin chào các bạn, tôi là Mèo con đây"*, rồi đặt tên là `Meo con`.
  2. Vào nhóm lệnh **Sound**, kéo lệnh `play sound Meo con` đặt ngay dưới lệnh `say`.

### 4. Thêm nhân vật thứ hai (chú Chó)
Nháy nút chọn nhân vật từ thư viện (*Sprite Library*) ở khu vực 4, chọn nhân vật Chó (`Dog2`) và bấm **OK**. Mỗi nhân vật có cửa sổ lập trình riêng: nháy chọn chú Chó và ghép chuỗi lệnh tương tự (`when <cờ xanh> clicked` $$\to$$ `play sound dog1` $$\to$$ `play sound Cho con` $$\to$$ `say "Chào các bạn, tôi là Cún con."` $$\to$$ `move 100 steps`).

Cuối cùng, vào thực đơn **File $$\to$$ Save** để lưu chương trình với tên *"Con vật biết nói chuyện"* (đuôi tệp `.sb2`).
