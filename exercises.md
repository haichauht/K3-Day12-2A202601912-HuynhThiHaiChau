# Phiếu Phản Ánh — K3 Ngày 12

> **Bài làm cá nhân.** Trả lời bằng lời của chính bạn, dựa trên những gì bạn
> quan sát được khi chạy code — không sao chép đáp án của người khác.
>
> Cách trả lời: thay dòng giữ chỗ bên dưới mỗi câu bằng câu trả lời.
> `grade.py` đếm số câu đã trả lời (15 điểm cho 10 câu).
>
> Họ và tên: Huỳnh Thị Hải Châu  Mã học viên: 2A202601912

---

### Câu 1 — Fail fast (CP1)

Trong `Settings`, `agent_api_key` không có giá trị mặc định nên app chết ngay
khi khởi động nếu thiếu biến môi trường. Hãy mô tả một tình huống cụ thể mà
việc "chết sớm" này cứu bạn, so với việc để mặc định `"changeme"`.

> Một tình huống cụ thể là khi tôi deploy lên Railway nhưng quên tạo biến
> `AGENT_API_KEY`. Nếu chương trình dùng khóa mặc định `"changeme"`, deployment
> vẫn có vẻ thành công và người ngoài có thể đoán khóa này để gọi `/ask`, làm
> phát sinh chi phí. Khi trường này không có mặc định, cấu hình sai bị phát hiện
> ngay lúc ứng dụng khởi động. Tôi nhìn thấy lỗi trong log deploy và sửa biến môi
> trường trước khi service nhận traffic, thay vì chỉ phát hiện sau khi API đã bị
> sử dụng.

---

### Câu 2 — Log cho máy đọc (CP1)

Chạy service và gọi `/ask` vài lần. Dán một dòng log JSON bạn thu được, rồi
nêu **hai** việc bạn làm được với dòng log đó mà `print("đã trả lời xong")`
không làm được.

> Một dòng log tôi thu được là:
>
> `{"event": "ask_completed", "level": "info", "timestamp": "2026-08-10T03:43:39.461450+00:00", "user_id": "sv01", "tokens_in": 6, "tokens_out": 38, "cost_usd": 2.37e-05}`
>
> Từ log này, tôi có thể nhóm theo `user_id` và cộng `cost_usd` để biết user nào
> dùng nhiều ngân sách nhất. Tôi cũng có thể đếm sự kiện theo `timestamp`, cộng
> số token vào/ra và tạo cảnh báo khi lưu lượng hoặc chi phí tăng bất thường.
> Dòng `print("đã trả lời xong")` không chứa các trường có cấu trúc nên không làm
> được hai việc đó một cách đáng tin cậy.

---

### Câu 3 — Kích thước image (CP2)

Build cả hai phiên bản và ghi lại số đo thật:

```bash
docker build -f <Dockerfile-1-stage> -t agent:single .
docker build -t agent:multi .
docker images | grep agent
```

| Bản | Dung lượng |
|-----|-----------|
| 1 stage (bản đầu) | 1.69 GB |
| Multi-stage | 270 MB |

Giải thích: phần dung lượng chênh lệch đó là những gì?

> Tôi build lại Dockerfile một stage ban đầu và đo được image `agent:single` là
> 1.69 GB, trong khi `agent:multi` là 270 MB, giảm khoảng 1.42 GB. Bản một stage
> dùng image `python:3.11` đầy đủ nên giữ lại nhiều gói hệ điều hành và công cụ
> build không cần thiết khi chạy ứng dụng. Bản multi-stage dùng base `slim`, cài
> dependency ở stage `builder`, rồi chỉ copy kết quả `/install` cùng code cần
> thiết sang runtime; toàn bộ môi trường build không đi vào image cuối.

---

### Câu 4 — Thứ tự lệnh trong Dockerfile (CP2)

Sửa một ký tự trong `app/main.py` rồi build lại. Với Dockerfile của bạn, những
layer nào được dùng lại từ cache, layer nào phải chạy lại? Nếu bạn đặt
`COPY . .` lên trước `RUN pip install` thì kết quả khác thế nào?

> Khi tôi chỉ sửa `app/main.py`, các layer của stage builder gồm `COPY
> requirements.txt` và `RUN pip install` vẫn được lấy từ cache vì
> `requirements.txt` không đổi. Các layer runtime trước bước `COPY app ./app`
> cũng được dùng lại; từ bước copy source bị thay đổi trở đi Docker phải tạo lại
> layer tương ứng và metadata của image. Vì vậy thư viện không bị cài lại. Nếu
> đặt `COPY . .` trước `RUN pip install`, chỉ một thay đổi trong source cũng làm
> layer copy đổi, khiến layer pip phía sau mất cache và phải tải/cài lại toàn bộ
> dependency.

---

### Câu 5 — Vì sao không chạy bằng root (CP2)

Container mặc định chạy bằng root. Mô tả chuỗi sự kiện dẫn từ "một lỗ hổng
trong code Python của bạn" tới "kẻ tấn công có quyền cao trên máy host", và
lệnh `USER` cắt đứt chuỗi đó ở chỗ nào.

> Nếu ứng dụng Python có lỗ hổng thực thi lệnh, kẻ tấn công trước hết chạy được
> lệnh với UID của process trong container. Nếu process là root, họ có quyền sửa
> mọi file trong container và khả năng gây hại sẽ lớn hơn nhiều; khi container
> còn được mount Docker socket, host volume, cấp capability nguy hiểm hoặc có lỗ
> hổng container escape, quyền root đó có thể được dùng để kiểm soát host. Lệnh
> `USER appuser` cắt chuỗi ngay ở bước đầu: mã bị chiếm quyền chỉ chạy dưới UID
> thường 10001, không có quyền root để sửa file hệ thống hay dùng tài nguyên đặc
> quyền. Đây không phải lớp bảo vệ tuyệt đối, nhưng làm giảm đáng kể phạm vi thiệt
> hại.

---

### Câu 6 — Cửa sổ trượt (CP3)

Rate limit của bạn dùng sliding window 60 giây. Nếu thay bằng cách đếm theo
phút đồng hồ (reset lúc giây 00), một người dùng có thể gửi tối đa bao nhiêu
request trong 2 giây liên tiếp khi hạn mức là 10/phút? Giải thích cách đạt được
con số đó.

> Người dùng có thể gửi tối đa 20 request trong khoảng 2 giây: gửi 10 request ở
> 10:00:59, sau đó bộ đếm phút cũ reset ở 10:01:00 và gửi thêm 10 request ở
> 10:01:00 hoặc 10:01:01. Cả hai phút đều không vượt hạn mức 10, nhưng thực tế
> hệ thống nhận 20 request gần như cùng lúc. Sliding window 60 giây vẫn nhìn thấy
> 10 request cũ nên sẽ chặn đợt tiếp theo.

---

### Câu 7 — Rate limit và cost guard (CP3)

Hai cơ chế này khác nhau ở điểm nào? Cho một tình huống mà rate limit cho qua
nhưng cost guard phải chặn, và một tình huống ngược lại.

> Rate limit giới hạn số request trong một khoảng thời gian, còn cost guard giới
> hạn tổng số tiền một user đã tiêu trong tháng. Ví dụ user chỉ gửi một request
> rất dài hoặc đã gần hết ngân sách tháng: rate limit vẫn cho qua vì số request
> thấp, nhưng cost guard phải trả 402. Ngược lại, user gửi nhiều câu hỏi rất ngắn
> trong vài giây khi tổng chi phí vẫn còn rất thấp: cost guard cho qua, nhưng
> rate limiter trả 429 vì vượt số request trong cửa sổ 60 giây.

---

### Câu 8 — /health khác /ready (CP4)

Nếu gộp hai endpoint làm một và cho nó kiểm tra Redis, chuyện gì xảy ra với cụm
3 container khi Redis mất kết nối 30 giây? Trả lời theo đúng thứ tự sự kiện.

> Nếu gộp hai endpoint và bắt health check phụ thuộc Redis, khi Redis mất kết nối
> thì cả ba container cùng trả 503. Orchestrator hiểu nhầm rằng cả ba process đã
> chết và restart đồng thời cả cụm. Trong lúc Redis vẫn lỗi, các container mới
> tiếp tục fail probe và có thể rơi vào vòng lặp restart, khiến không còn
> instance ổn định để phục vụ traffic. Khi Redis quay lại, ứng dụng vẫn phải chờ
> các container khởi động lại. Với thiết kế hiện tại, `/health` vẫn trả 200 để
> process không bị restart, còn `/ready` trả 503 để load balancer chỉ tạm ngừng
> gửi request tới instance chưa dùng được Redis.

---

### Câu 9 — Stateless (CP4)

Chạy `docker compose up --scale agent=3` rồi gọi `/ask` nhiều lần với cùng một
`X-User-Id`. Quan sát `history_length` trong response. Nếu lịch sử được lưu
trong một dict Python thay vì Redis, bạn sẽ thấy con số đó thay đổi thế nào?

> Khi dùng Redis chung, mỗi request thêm hai message (`user` và `assistant`), nên
> `history_length` quan sát được tăng theo 0, 2, 4, 6... dù request được chuyển
> qua các instance khác nhau. Hai `ConversationStore` khác nhau trong test cũng
> đọc được dữ liệu mà nhau đã ghi vì state nằm trong Redis. Nếu dùng dict Python,
> mỗi container có một bản lịch sử riêng; qua load balancer tôi có thể thấy số
> liệu nhảy kiểu 0, 0, 0, 2, 2 tùy request rơi vào A, B hay C. Khi container
> restart, lịch sử trong dict của container đó còn mất hoàn toàn.

---

### Câu 10 — Deploy thật (CP5)

Ghi lại **một** lỗi bạn gặp khi deploy lên cloud (build fail, health check
timeout, sai REDIS_URL, app không đọc `$PORT`...): thông báo lỗi là gì, bạn
tìm ra nguyên nhân bằng cách nào, và sửa ra sao?

> Sau khi deploy Railway, một lần gọi `/ready` của tôi trả `502` với thông báo
> `Application failed to respond`; trước đó còn có một request 404 khi domain vừa
> được tạo. Tôi vào deployment kiểm tra agent và Redis, kiểm tra lại `REDIS_URL`
> là reference `${{day12-redis.REDIS_URL}}`, lưu biến và deploy lại. Sau đó tôi
> đợi deployment chuyển hẳn sang `ACTIVE` thay vì gọi lúc đang chuyển phiên bản.
> Khi chạy lại, `/health` trả 200 và `/ready` trả
> `{"status":"ready","redis":true}`. Qua lỗi này tôi hiểu rằng cần phân biệt
> lỗi code với khoảng thời gian routing/service chưa ổn định trong lúc deploy,
> đồng thời phải kiểm tra readiness chứ không chỉ nhìn trạng thái build thành
> công.
