
---

# Sao chép File / Thư mục từ Google Drive khác về Google Drive của bạn

Tài liệu này hướng dẫn cách **sao chép file hoặc thư mục được chia sẻ từ Google Drive của người khác về Google Drive của bạn** mà **không cần tải về máy rồi upload lại**.

Phương pháp này sử dụng **server-side copy (sao chép trực tiếp trên hạ tầng Google)**, giúp tốc độ nhanh hơn rất nhiều so với cách truyền thống.
(Nội dung tham khảo từ: [https://vtechtin.com/copy-file-hoac-folder-tu-google-drive-khac-ve-google-cua-minh/](https://vtechtin.com/copy-file-hoac-folder-tu-google-drive-khac-ve-google-cua-minh/))

---

## Vì sao nên dùng cách này?

Cách thủ công (Download → Upload) có nhiều hạn chế:

* Phụ thuộc hoàn toàn vào **tốc độ Internet cá nhân**
* Vừa tải xuống vừa tải lên → **tốn gấp đôi thời gian**
* Tiêu tốn tài nguyên máy tính

Ví dụ:

* File 4GB
* Mạng ~1Gbps (~100MB/s)
* Download ~40 giây + Upload ~40 giây → **~80 giây**

Trong khi đó, với **server-side copy**, Google Drive sẽ sao chép file **ngay trên máy chủ của Google**, thường chỉ mất **vài giây**, gần như không phụ thuộc vào mạng của bạn.

---

## Yêu cầu

Trước khi bắt đầu, bạn cần:

1. Một tài khoản Google Drive (nơi lưu file sau khi copy)
2. Quyền truy cập vào file/thư mục nguồn (Shared with me hoặc link chia sẻ)
3. Biết thao tác cơ bản với Google Drive
   (Google Colab là lợi thế, nhưng không bắt buộc nếu dùng sẵn script)

---

## Hướng dẫn từng bước

### Bước 1: Tạo thư mục đích trên Google Drive

1. Truy cập Google Drive của bạn
2. Tạo một thư mục mới để chứa dữ liệu sao chép
   Ví dụ:

   ```text
   MyDrive/
   └── Incoming/
   ```
3. Mở thư mục → sao chép **Folder ID** (phần sau `folders/` trên URL)
4. (Nếu cần) cấp quyền **Editor** cho script hoặc tài khoản thực thi

---

### Bước 2: Thực hiện sao chép bằng server-side script

Phương pháp phổ biến là dùng **Google Colab script** để kích hoạt sao chép nội bộ:

1. Mở file Colab/script được cung cấp
2. Đăng nhập **bằng tài khoản Google Drive của bạn**
3. Điền thông tin:

   * Link file/thư mục nguồn (Google Drive được chia sẻ)
   * Folder ID của thư mục đích
4. Nhấn **Run ▶**
5. Chấp nhận các quyền truy cập Google Drive khi được yêu cầu
6. Đợi script chạy xong

Google Drive sẽ tự động sao chép toàn bộ dữ liệu từ Drive nguồn sang Drive của bạn **mà không tải qua máy cá nhân**.

---

## Kết quả đạt được

* File/thư mục xuất hiện trực tiếp trong Google Drive của bạn
* Tốc độ sao chép rất nhanh
* Không tiêu tốn băng thông Internet đáng kể
* Phù hợp cho **file lớn** hoặc **folder nhiều dữ liệu**

---

## Lưu ý quan trọng

* Google Drive **không hỗ trợ copy folder giữa các tài khoản trực tiếp trên giao diện web**
* Sau khi copy, bạn sẽ **toàn quyền sở hữu dữ liệu**
* Dữ liệu vẫn tồn tại ngay cả khi người chia sẻ **thu hồi quyền truy cập**
* Có thể áp dụng cho:

  * Backup dữ liệu
  * Chuyển dữ liệu giữa nhiều Drive
  * Lưu trữ tài nguyên dùng chung

---

## Trường hợp sử dụng phổ biến

* Sao lưu dữ liệu được chia sẻ
* Chuyển tài nguyên học tập / làm việc về Drive cá nhân
* Copy nhanh dataset, video, source code dung lượng lớn
* Tránh bị mất dữ liệu khi owner gốc xóa hoặc khóa chia sẻ

---

## Tham khảo

* Bài viết gốc:
  [https://vtechtin.com/copy-file-hoac-folder-tu-google-drive-khac-ve-google-cua-minh/](https://vtechtin.com/copy-file-hoac-folder-tu-google-drive-khac-ve-google-cua-minh/)

---

