# Log Graph
*   commit 40295b265eb88c4c03be2be4818a6944fae5bf30 (HEAD -> main)
|\  Merge: e008627 e83be2a
| | Author: hieupdm-cyber <sp.hieupdm@gmail.com>
| | Date:   Mon Dec 7 08:49:55 2026 +0700
| | 
| |     add: navigation menu
| | 
| * commit e83be2a27504e9c16af06c32911c1b78670c13dc (feature/nav-menu)
|/  Author: hieupdm-cyber <sp.hieupdm@gmail.com>
|   Date:   Mon Dec 7 08:49:14 2026 +0700
|   
|       add: navigation menu
| 
* commit e008627cb433763e26999453a94b7f249caa917e
| Author: hieupdm-cyber <sp.hieupdm@gmail.com>
| Date:   Mon Dec 7 08:39:30 2026 +0700
| 
|     add: legacy code
| 
* commit 299def9a1be6e34eee40a3b667d6980379402519
  Author: hieupdm-cyber <sp.hieupdm@gmail.com>
  Date:   Mon Dec 7 08:38:19 2026 +0700
  
      add: README.md


# Discussion
## 1. Tại sao em dùng <ul> (danh sách không thứ tự) mà không dùng <ol> (danh sách có thứ tự) cho Menu trang web?

Em sử dụng <ul> thay vì <ol> vì các mục trong menu điều hướng không yêu cầu một thứ tự bắt buộc. Người dùng có thể truy cập bất kỳ mục nào mà không cần thực hiện tuần tự.

## 2. Điều gì sẽ xảy ra nếu em đang ở nhánh feature/nav-menu, em chỉnh sửa file nhưng quên commit, rồi em checkout thẳng sang nhánh main?

Trường hợp 1: Các thay đổi không xung đột

Git cho phép chuyển sang nhánh main. Những thay đổi chưa commit sẽ được mang theo sang nhánh main vì chúng vẫn nằm trong Working Directory hoặc Staging Area, chưa được lưu vào commit của nhánh feature/nav-menu.

Trường hợp 2: Các thay đổi có nguy cơ bị ghi đè

Git sẽ từ chối chuyển nhánh để bảo vệ dữ liệu và hiển thị thông báo lỗi:
error: Your local changes to the following files would be overwritten by checkout.
Please commit your changes or stash them before you switch branches.


Cách xử lý:
- git commit: Lưu lại những thay đổi trước khi chuyển nhánh.
- git stash: Tạm cất những thay đổi chưa hoàn thành.
- git restore: Hủy những thay đổi chưa được stage nếu không còn cần thiết.