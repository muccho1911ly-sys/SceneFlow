# SceneFlow

SceneFlow là hệ thống truy hồi ảnh và keyframe đa phương thức cho Castle5000, phát triển trong đồ án DS314 tại Trường Đại học Công nghệ Thông tin, ĐHQG TP.HCM. Hệ thống hỗ trợ tìm theo văn bản, ảnh mẫu, đối chiếu keyframe và gửi đáp án KIS/QA lên DRES.

## Thành viên

| Họ tên | MSSV |
|---|---|
| Phạm Minh Tuấn | 24521938 |
| Đặng Nguyễn Tú Trinh | 24521858 |
| Nguyễn Ngọc Như Quỳnh | 24521509 |
| Lê Thị Hà Phương | 24521413 |

Nhóm DonanChum, lớp DS314.R11. Giảng viên Trần Quang Linh.

## Cấu trúc

- `backend/` — FastAPI, mô hình embedding, truy hồi FAISS, API DRES.
- `backend/configs/` — cấu hình mô hình và chỉ mục.
- `backend/scripts/` — chuẩn bị dữ liệu, xây chỉ mục, truy vấn và kiểm tra.
- `frontend/` — React, Vite, giao diện tìm kiếm và hàng đợi nộp bài.
- `data/DS314/` — dữ liệu tải riêng, được Git bỏ qua.

## Môi trường

Hướng dẫn cho Windows PowerShell, Python 3.13 64-bit và Node.js 24. Một số model cần GPU NVIDIA và CUDA, đặc biệt Qwen3-VL 4-bit. SigLIP2 có thể chạy CPU với thời gian nạp và truy vấn lâu hơn. Cần Internet để tải thư viện và trọng số model.

## Cài đặt

```powershell
git clone https://github.com/muccho1911ly-sys/SceneFlow.git
cd SceneFlow
cd backend
py -3.13 -m venv venv
.\venv\Scripts\python.exe -m pip install -r ..\requirements.txt
$env:HF_HOME = "$PWD\.cache\huggingface"
$env:HF_HUB_DISABLE_XET = "1"
.\venv\Scripts\python.exe scripts\setup_ds314_large_models.py
```

Script setup tải trọng số SigLIP2 và Qwen3-VL và chuẩn bị runtime riêng. Jina CLIP tải trọng số khi sử dụng lần đầu. Quá trình tải có thể tốn nhiều dung lượng.

## Tải và đặt dữ liệu

Nhận các file ZIP từ nguồn dữ liệu của nhóm hoặc ban tổ chức. Giải nén để có cấu trúc sau tại thư mục gốc:

```text
data/DS314/
  keyframes/Batch1/DS314_V08/000006.jpg
  map-keyframes/Batch1/DS314_V08.csv
  database/
    faiss_hnsw_siglip2_so400m/
      keyframes.faiss
      metadata.csv
      vectors_fp32.npy
    faiss_hnsw_siglip2_giant/
    faiss_hnsw_qwen3_vl_2b/
    faiss_hnsw_jina_clip_v2/
  experiments/embeddings/   # tùy chọn, dùng khi xây lại chỉ mục
  videos/                   # tùy chọn, dùng để phát video
```

Mỗi thư mục chỉ mục cần đủ ba file như thư mục SigLIP2 ở trên. Các model CLIP B/32 và SigLIP2 384 có thể có chỉ mục bổ sung. Dữ liệu và trọng số không được phân phối qua Git. Nếu chỉ nhận ảnh và embedding, cần metadata đã chuẩn hóa đường dẫn trước khi chạy script xây chỉ mục.

## Chạy backend

Từ thư mục `backend` trong cửa sổ PowerShell đã cài môi trường:

```powershell
$env:HF_HOME = "$PWD\.cache\huggingface"
$env:HF_HUB_DISABLE_XET = "1"
.\venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Mở http://127.0.0.1:8000/api/health để xem trạng thái và http://127.0.0.1:8000/docs để xem API. Trạng thái `ok` yêu cầu ít nhất một chỉ mục tải thành công.

## Chạy frontend

Mở PowerShell thứ hai tại thư mục gốc:

```powershell
cd frontend
'VITE_API_BASE_URL=/' | Set-Content -Encoding ascii .env.local
npm ci
npm run dev
```

Mở http://127.0.0.1:5173/. Vite chuyển tiếp `/api` và `/static` đến cổng 8000.

## Xây chỉ mục, truy vấn và đánh giá

Chạy từ thư mục `backend` với môi trường ảo đã cài.

```powershell
# Xây lại chỉ mục từ embedding và metadata đã chuẩn hóa
.\venv\Scripts\python.exe scripts\build_ds314_database.py

# Truy vấn qua API đang chạy
$body = @{ dataset = 'ds314'; model_key = 'siglip2_so400m'; query = 'a person holding a cup'; top_k = 3; use_translate = $false; use_split = $false; search_mode = 'semantic' } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/search -ContentType application/json -Body $body

# Kiểm tra truy hồi văn bản, ảnh và độ tương đồng embedding
.\venv\Scripts\python.exe scripts\smoke_ds314_queries.py --models siglip2_so400m
```

Script kiểm tra tạo hoặc cập nhật `data/DS314/database/query_smoke_report.json`. Đánh giá truy vấn với model khác cần trọng số và runtime tương ứng. Có thể dùng thêm `evaluation/` để nghiên cứu các công cụ đánh giá trong dự án.

## Ví dụ đầu vào và đầu ra

Đầu vào tìm kiếm là câu `a person holding a cup`, chọn Semantic và model SigLIP2 SO400M. Kết quả gồm danh sách ảnh xếp theo điểm tương đồng, Video ID, frame ID và URL ảnh. Ví dụ một định danh frame là `DS314_V19/002606`.

Khi nộp KIS, hệ thống chuyển định danh này thành:

```json
{"answerSets":[{"answers":[{"mediaItemName":"day1_Kitchen_19_2606","mediaItemCollectionName":"castle5000"}]}
```

Khi nộp QA, ví dụ đáp án 3:

```json
{"answerSets":[{"answers":[{"text":"3"}]}]}
```

Đăng nhập bằng tài khoản DRES trong Settings, chọn Evaluation ID nếu cần, rồi dùng Submit KIS trên ảnh hoặc Open Queue → QA. DRES trả kết quả chấm KIS hoặc trạng thái chờ chấm QA.

## Tính năng và giới hạn

Semantic tìm theo văn bản, Similarity tìm theo ảnh mẫu, Fusion kết hợp điểm từ nhiều model. Giao diện có lọc Video ID, Top K và xem keyframe lân cận. Temporal cần metadata thời gian. OCR và ASR đang tắt trong cấu hình DS314. Color cần chỉ mục màu riêng. Phát video cần file MP4.

## Cấu hình và thông tin đăng nhập

Cấu hình chính nằm trong `backend/configs/app.yaml`. Giữ mật khẩu và API key ngoài mã nguồn. Biến môi trường frontend có thể đặt trong `frontend/.env.local`, được Git bỏ qua. Không đưa thông tin bí mật vào biến bắt đầu bằng `VITE_` vì chúng có thể xuất hiện trong bundle trình duyệt.
