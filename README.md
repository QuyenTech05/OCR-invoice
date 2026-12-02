# OCR Invoice

Hệ thống OCR hóa đơn tiếng Việt, nhận dạng văn bản và trích xuất thông tin hóa đơn bán hàng thành dữ liệu có cấu trúc.

## Tính năng

- Nhận dạng văn bản tiếng Việt từ ảnh hóa đơn.
- Phát hiện và nhận dạng bố cục hóa đơn.
- Trích xuất thông tin hóa đơn dưới dạng JSON.
- Hỗ trợ lưu kết quả phục vụ xử lý tiếp theo.

## Yêu cầu

- Python 3.9
- PyTorch 1.13.1
- PaddlePaddle GPU 2.5.2
- CUDA 11.6
- GPU NVIDIA được khuyến nghị khi chạy mô hình OCR.

## Cài đặt

```bash
conda create -n invoice_env python=3.9
conda activate invoice_env
pip install -r requirements.txt

# Cài PyTorch tương thích CUDA 11.6
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu116

# Cài PaddlePaddle GPU và PaddleNLP
python -m pip install paddlepaddle-gpu==2.5.2 paddlenlp==2.5.2
```

## Tải weights

Weights của mô hình được phát hành riêng:

```bash
wget https://github.com/HoVDuc/OCR-invoice/releases/download/v0.2/weights.tar.xz
tar -xf weights.tar.xz -C ./src/
```

## Chạy inference

```bash
python infer.py --use_gpu --det_limit_type='min'
```

Một số tham số chính:

- `--use_gpu`: chạy mô hình trên GPU.
- `--det_limit_type`: giới hạn kích thước ảnh đầu vào, nhận `max` hoặc `min`.

## Demo

- [Google Colab demo](https://colab.research.google.com/drive/1BMDhx9qrrCrFNYobLh-HUr3jeVxYL6Oi?usp=sharing)
- [Invoice dataset](https://drive.google.com/file/d/1WKz_K7f_c6hlbSzedeLARUMjy6TO_hnA/view?usp=drive_link)

![Demo](doc/image/demo1.png)

## Cấu trúc kết quả

Hệ thống trả về dữ liệu hóa đơn theo dạng JSON, gồm thông tin người bán, địa chỉ, thời gian, danh sách sản phẩm và tổng tiền:

```json
{
  "SELLER": "VinCommerce",
  "ADDRESS": "TP. Cẩm Phả, Quảng Ninh",
  "TIMESTAMP": "ngày bán: 15/08/2020 09:47",
  "PRODUCTS": [],
  "TOTAL_COST": "331.142"
}
```
