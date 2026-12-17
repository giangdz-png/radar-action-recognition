# Nhận dạng hành động bằng radar FMCW

Phân loại 6 hành động từ tín hiệu radar: đi bộ, ngồi xuống, đứng dậy, nhặt đồ, uống nước và ngã. Tín hiệu thô được chuyển thành ảnh micro-Doppler rồi đưa vào mạng MobileNetV2 + Transformer.

![Ảnh micro-Doppler của 6 hành động](images/spectrograms.png)

## Dữ liệu

[Radar signatures of human activities](https://doi.org/10.5525/gla.researchdata.848), Đại học Glasgow. Dữ liệu được chia theo người, mỗi người chỉ nằm trong một tập.

| Tập | Số mẫu | Số người |
|---|---|---|
| Huấn luyện (5 fold) | 982 | 56 |
| Test | 179 | 10 |
| Test ngoài, người cao tuổi | 572 | 39 |

## Phương pháp

1. Range FFT và lọc thông cao để bỏ vật đứng yên.
2. STFT với ba cửa sổ 100, 200, 400 ms, ghép thành ảnh 3 kênh 224×224.
3. MobileNetV2 (học sẵn trên ImageNet) trích đặc trưng, sau đó là 2 lớp Transformer Encoder và lớp phân loại.

Mô hình có 3,07 triệu tham số. Kết quả cuối là trung bình của 5 mô hình ứng với 5 fold.

## Kết quả

| Tập | Accuracy | Macro-F1 |
|---|---|---|
| Cross-validation | 91,3 ± 7,9% | 91,6% |
| Test | 95,0% | 94,9% |
| Người cao tuổi (5 hành động, không có ngã) | 86,5% | 86,9% |

Với hành động ngã trên tập test, precision đạt 100% và recall đạt 93,3%. Trên tập người cao tuổi không có lần nào báo ngã nhầm.

<img src="images/confusion_matrix.png" width="480">

Mô hình còn nhầm giữa uống nước và nhặt đồ vì hai hành động này có ảnh micro-Doppler khá giống nhau.

## Cách chạy

Mở `radar_har_mobilenetv2_transformer.ipynb` trên Google Colab, chọn GPU T4 rồi chạy lần lượt các ô. Notebook tự tải bộ dữ liệu (khoảng 2 GB) và lưu kết quả vào Google Drive.

## Tài liệu tham khảo

- F. Fioranelli et al., "Radar signatures of human activities", University of Glasgow, 2019.
- Gu et al., "IR-ST: A Lightweight Transformer Network for Human Fall Detection Based on FMCW Radar", *IEEE Sensors Journal*, 2023.
- M. Sandler et al., "MobileNetV2: Inverted Residuals and Linear Bottlenecks", CVPR 2018.

Đồ án môn học, nhóm 3 người, Đại học Bách khoa Hà Nội.
