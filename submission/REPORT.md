# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · CLI (CloudFormation + `aws/lab.sh`) |
| Tên lab và Region | `day16-minh-cli` · `ap-southeast-2` |
| Release, provider và model | `v1` · `deepseek` · `deepseek-chat` |
| Image digest | `sha256:62565f3108f2c0e3523efd5ba67f482c58de52f5f3203d2c14545f910e025f8f` |

## Deploy và kiểm chứng API

### 1. Triển khai (`./aws/lab.sh deploy v1`)
- Image pushed to ECR: `<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/day16-minh-cli:v1@sha256:62565f3108f2c0e3523efd5ba67f482c58de52f5f3203d2c14545f910e025f8f`
- Xác nhận dịch vụ ECS Fargate đang chạy (`aws ecs describe-services --region "$AWS_REGION" --cluster "$LAB_NAME" --services chatbot`):

```json
{
    "status": "ACTIVE",
    "desired": 1,
    "running": 1
}
```

### 2. Kiểm chứng API (`./aws/lab.sh verify`)

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "deepseek-chat", "provider": "deepseek", "request_id": "b3b9889a06204af4b9688640c22bf355", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud:\n\n**AWS**\n1. Đóng gói chatbot thành container image.\n2. Lưu image trong **ECR**.\n3. **ECS** điều phối service, **Fargate** cung cấp compute.\n4. Logs gửi về **CloudWatch**.\n\n**Google Cloud**\n1. Đóng gói chatbot thành container image.\n2. Lưu image trong **Artifact Registry**.\n3. **Cloud Run** phục vụ container.\n4. Logs gửi về **Cloud Logging**.\n\nĐiểm chung: build image → push lên registry → deploy lên dịch vụ chạy container → theo dõi log."}
```

- Health (`/healthz`): `ok`
- Release / Provider / Model: `v1` / `deepseek` / `deepseek-chat`
- `request_id`: `b3b9889a06204af4b9688640c22bf355`

## Đối chiếu log

Log truy xuất từ CloudWatch Log Group `/ecs/day16-minh-cli` bằng `./aws/lab.sh logs | grep -F "b3b9889a06204af4b9688640c22bf355"`:

```text
2026-11-30T10:28:51.443000+00:00 ecs/chatbot/0167088ac7bb4d90a75019b84a3fefc4 INFO:     chat_ok request_id=b3b9889a06204af4b9688640c22bf355 version=v1 latency_ms=2652 tool_calls=2
```

- `request_id` khớp với CP2: `b3b9889a06204af4b9688640c22bf355`
- `version`: `v1`
- `latency_ms`: `2652`
- `tool_calls`: `2`

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user chạy AWS CLI (`arn:aws:iam::<AWS_ACCOUNT_ID>:user/Minh` qua profile `day16-sandbox`), dùng để tạo/cập nhật/xóa CloudFormation stack (`aws/infra.yaml`), đăng nhập & push Docker image lên ECR, tạo tham số key trong SSM Parameter Store và đọc log trên CloudWatch.
- **Danh tính runtime:** ECS **Task Execution Role** (`ecs-tasks.amazonaws.com` kèm điều kiện `aws:SourceAccount`), chỉ được cấp quyền tối thiểu để kéo image từ ECR repo của lab (`day16-minh-cli`), ghi log vào `/ecs/day16-minh-cli`, và đọc đúng ARN của tham số key trong SSM Parameter Store. Container không cần gắn ECS Task Role vì chatbot chỉ gọi API của LLM provider qua HTTPS.
- **Đường đi của request:** Máy cá nhân → Public IPv4 của ECS Fargate task tại cổng TCP `8080` → Security Group chỉ mở inbound TCP `8080` cho đúng IPv4 `/32` của máy gọi (`STUDENT_CIDR`) → ứng dụng FastAPI + LangChain agent trong container → outbound HTTPS (TCP `443`) tới DeepSeek API (`https://api.deepseek.com`).
- **Cách runtime nhận secret:** Giá trị `LLM_API_KEY` được lưu trong **AWS SSM Parameter Store** dạng `SecureString` (không đóng gói vào Docker image và không ghi ra log). Khi khởi động task, ECS đọc secret từ đúng ARN trong trường `Secrets` của Task Definition và inject vào biến môi trường `LLM_API_KEY` của container.

## Dọn tài nguyên

- Lệnh đã chạy: `./aws/lab.sh destroy`
- Tên lab và Region: `day16-minh-cli` · `ap-southeast-2`
- Bằng chứng hoàn tất:

```text
day16-minh-cli  ap-southeast-2
cleanup_ok lab=day16-minh-cli
```

## Phần tự chọn hoặc lỗi còn gặp

- Không thực hiện phần L4 tự chọn (`v1 → v2 → v1`).
- Trong quá trình triển khai gặp 2 vấn đề đã xử lý xong:
  1. Account sandbox có Service Control Policy (SCP) giới hạn Region → chuyển sang `ap-southeast-2` (Sydney) theo đúng phạm vi được phép.
  2. Trên Windows Git Bash (MINGW64), dùng hàm shell wrapper cho `aws` và `python3` để chuẩn hóa đường dẫn `file://` và giữ nguyên đường dẫn `/day16/...`, `/ecs/...` mà không cần sửa source code của lab.
