# Hướng dẫn sửa báo cáo trên GitHub (qua Pull Request)

Repository: https://github.com/Habidayne/PTSL_Report

Trước khi sửa, hãy đăng nhập tài khoản GitHub và tải file `Main.pdf` trên repo về xem phần mình phụ trách.

## Cách 1: Sửa trực tiếp trên web GitHub (không cần cài Git)

1. Vào thư mục `Chapters/` và mở đúng file chương của mình (ví dụ `Chuong5.tex`).
2. Bấm biểu tượng bút chì (Edit this file) ở góc trên bên phải. Nếu GitHub hiện nút **Fork this repository** thì bấm đồng ý.
3. Sửa xong, bấm nút **Commit changes...** ở góc trên bên phải, ghi ngắn gọn nội dung đã sửa rồi bấm **Propose changes**.
4. Bấm nút **Create pull request** để gửi cho nhóm trưởng duyệt.
5. Nếu cần thay ảnh mới (Việt hóa đồ thị): vào bản Fork của mình, mở thư mục `figures/`, chọn **Add file** > **Upload files** (đặt đúng tên file cũ), sau đó bấm **Contribute** > **Open pull request**.

## Cách 2: Sửa trên máy bằng Git + TeXstudio/VS Code

1. Bấm nút **Fork** ở góc trên bên phải repo để tạo bản sao về tài khoản của bạn.
2. Clone bản Fork về máy, sửa file rồi push lên Fork của bạn:

```bash
git clone https://github.com/<ten-github-cua-ban>/PTSL_Report.git
cd PTSL_Report
git add Chapters/ChuongX.tex figures/...
git commit -m "Sua Chuong X: ..."
git push
```

3. Lên trang GitHub bản Fork, bấm **Contribute** > **Open pull request**.

## Lưu ý

- Chỉ sửa đúng file chương và ảnh mình phụ trách; không đẩy file phụ (`.aux`, `.log`, `.synctex.gz`, ...) và không sửa `Main.pdf`.
- Tạo Pull Request xong nhắn lên nhóm để nhóm trưởng xem diff và duyệt Merge.
