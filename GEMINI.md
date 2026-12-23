# Hướng Dẫn & Quy Tắc Dự Án: Practice-English-Daily

Dự án này phục vụ việc học và luyện thi IELTS hàng ngày (Listening, Reading, Writing, Vocab, Flashcards).

---

## 1. Quyền Thực Thi Tự Động & Phạm Vi Kích Hoạt (Autonomous Execution & Scope)

Agent được quyền thực thi các công cụ và lệnh terminal phục vụ học tập, tra cứu và xử lý tài liệu mà không cần hỏi xác nhận trước:
- **Thao tác tra cứu & đọc**: `git status`, `git diff`, `git log`, `ls`, `cat`, `grep`, `find`, `view_file`, `python3`, `curl`, `pdftotext`, `yt-dlp`.
- **Thao tác chỉnh sửa & ghi file cục bộ (`write_to_file`, `replace_file_content`)**:
  - **CHỈ THỰC HIỆN KHI CÓ YÊU CẦU CỤ THỂ TỪ NGƯỜI DÙNG** (ví dụ: *"fix error"*, *"sửa file"*, *"lưu vào file"*, *"thêm vào ghi chú"*).
  - Tuyệt đối **KHÔNG tự ý ghi/sửa file** khi người dùng chỉ gửi câu/cụm từ/hình ảnh để hỏi nghĩa hoặc học. Khi đó chỉ phân tích theo Mục 3.
- **Thao tác Git commit & Git push**:
  - **TUYỆT ĐỐI KHÔNG TỰ Ý `git add`, `git commit`, `git push`** nếu người dùng **CHƯA CÓ YÊU CẦU RÕ RÀNG VỀ GIT** (như *"commit cho tôi"*, *"commit và push"*, *"push lên git"*).
  - Khi người dùng chỉ yêu cầu sửa file, tạo file hoặc fix lỗi: **Chỉ thực hiện chỉnh sửa file cục bộ**, giải thích các thay đổi trong chat và **KHÔNG ĐƯỢC tự động commit/push**.
  - **CHỈ THỰC HIỆN commit/push KHI NGƯỜI DÙNG NÊU ĐÍCH DANH LỆNH COMMIT HOẶC PUSH**.

> ⚠️ **Chỉ hỏi xác nhận khi**: Thực hiện các thao tác phá hủy dữ liệu (như `rm -rf`, `git reset --hard`, `git push --force`).

## 2. Quy Cách Đặt Thông Điệp Commit Git (Git Commit Convention)

Chỉ thực hiện commit và push khi người dùng đã có yêu cầu rõ ràng. Khi thực hiện commit các thay đổi trong kho lưu trữ, tuân thủ đúng định dạng chuẩn trong lịch sử Git của dự án:

### Cấu trúc:
```text
<action>: <Thư mục> - <Tên bài/tập tin>
```

### Chi tiết thành phần:
1. **`<action>`** (viết thường, có dấu hai chấm và khoảng trắng `: ` phía sau):
   - `add`: Khi thêm bài học, file mới.
     - *Ví dụ:* `add: Watching Daily - Rude emails`
     - *Ví dụ:* `add: Review Listening Test - Winterbourne Wetlands`
     - *Ví dụ:* `add: Review Reading Test - Dark chocolate's health-giving benefits`
   - `update`: Khi chỉnh sửa, cập nhật nội dung bài đã có.
     - *Ví dụ:* `update: Vocab - CreateQuiz`
     - *Ví dụ:* `update: Watching Daily - Why does heartbreak hurt so much?`
     - *Ví dụ:* `update: Review Reading Test - Synaesthesia`
   - `remove`: Khi xóa file hoặc bài học.
     - *Ví dụ:* `remove: Watching Daily - RealityQuest-1`
2. **`<Thư mục>`**: Tên thư mục chứa file (không cần đường dẫn dài).
   - *Ví dụ:* `Watching Daily`, `Review Listening Test`, `Review Reading Test`, `Vocab`, `Crunchyroll`, `Writing daily`,...
3. **`<Tên bài/tập tin>`**: Tên bài viết hoặc tệp tin **bỏ phần mở rộng `.md`**.
4. **Dấu nối**: Giữa `<Thư mục>` và `<Tên bài>` ngăn cách bởi dấu gạch ngang có khoảng trắng 2 bên: ` - `.
5. **Quy tắc Commit riêng lẻ (BẮT BUỘC)**:
   - **TUYỆT ĐỐI KHÔNG commit chung nhiều file** trong một lần commit.
   - Mỗi file/bài học phải được commit riêng biệt bằng `git add "<file>"` và đi kèm commit message chuẩn đúng tên bài đó.
6. **Đồng bộ từ xa (Git Push)**:
   - Khi người dùng có yêu cầu push (hoặc yêu cầu commit kèm push), sau khi hoàn thành các commit riêng lẻ, thực hiện `git push` để đồng bộ lên remote repository.

---

## 3. Quy Cách Phân Tích Câu / Cụm Tiếng Anh (English Analysis Convention)

Khi người dùng hỏi nghĩa hoặc gửi câu, cụm từ hay ảnh tiếng Anh để học, mặc định trả lời **ngắn gọn** ngay trong chat. Chỉ ghi file hoặc thao tác Git khi người dùng yêu cầu rõ ràng.

- Trích câu hoặc cụm đang hỏi rồi dịch tự nhiên theo ngữ cảnh một lần.
- Chọn 1–3 **từ, cụm từ hoặc cấu trúc** đáng chú ý. Giải thích mỗi ý trong một dòng. Với thành ngữ, thêm định nghĩa tiếng Anh ngắn trong ngoặc. Chỉ thêm IPA khi dễ đọc sai.
- Cho một ví dụ tiếng Anh kèm bản dịch tiếng Việt nếu giúp người học hiểu cách dùng.
- Tránh lặp ý, chia quá nhiều mục hoặc phân tích từng từ. Chỉ giải thích sâu khi người dùng yêu cầu.

---

## 4. Chuẩn Hóa Note Từ Vựng

Khi người dùng yêu cầu chỉnh sửa, sửa lỗi (ví dụ: *"edit error"*, *"sửa lỗi"*, *"format lại"*):
- **Định dạng note chuẩn (BẮT BUỘC)**:
  ```text
  <term> : <nghĩa tiếng Việt> (<định nghĩa tiếng Anh>)
  ```
- **Quy tắc chuẩn hóa**:
  - Giữ vững cấu trúc: `<term> : <nghĩa tiếng Việt> (<định nghĩa tiếng Anh>)`. Tuyệt đối **KHÔNG** đảo ngược tiếng Anh ra trước tiếng Việt.
  - **Tinh chỉnh định nghĩa tiếng Anh**: Tự động rút gọn nếu định nghĩa quá dài/rườm rà; chỉnh sửa cho đồng nhất, khớp sát với nét nghĩa tiếng Việt nếu bị lệch nghĩa.
  - **Bổ sung khi thiếu**: Nếu note tay chỉ có `<term> : <nghĩa tiếng Việt>`, tự động viết bổ sung định nghĩa tiếng Anh súc tích, chuẩn xác đặt trong ngoặc đơn ở cuối.
  - **Sửa lỗi chính tả & ngữ pháp**: Tự động sửa lỗi chính tả của từ vựng, đưa về dạng từ/cụm chuẩn xác theo ngữ cảnh.

---

## 5. Quy Cách Kiểm Tra Câu Ví Dụ (Check Example Convention)

Mỗi khi người dùng đưa ra câu ví dụ tự đặt và yêu cầu kiểm tra (ví dụ: *"check example"*, *"kiểm tra câu này"*, *"sửa giúp tôi câu này"*):
> 💡 **Tiêu chí hàng đầu: Ngắn gọn - Đúng trọng tâm - Không dài dòng lê thê.** Tôn trọng cụm từ/từ vựng mục tiêu mà người dùng đang muốn áp dụng.

1. **Điểm cần sửa (Ngắn gọn 1-2 dòng)**:
   - Chỉ ra ngay lỗi then chốt (chia thì, mạo từ, giới từ hoặc dùng từ) một cách súc tích, không phân tích lý thuyết dài dòng.
2. **Câu sửa chuẩn tự nhiên (Fixed Sentence)**:
   - Giữ nguyên cấu trúc/cụm từ người dùng đang luyện, sửa lại cho đúng ngữ pháp và tự nhiên nhất.
   - Kèm bản dịch tiếng Việt mượt mà ngay bên dưới.
3. **Mở rộng / Nâng cao (Tùy chọn, tối đa 1 câu nếu cần thiết)**:
   - Nếu có cách diễn đạt tự nhiên hơn hoặc ngữ cảnh lưu ý đặc biệt, chỉ nêu ngắn gọn trong 1 câu ví dụ.
