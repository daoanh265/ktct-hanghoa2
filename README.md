# Bài Giảng Kinh Tế Chính Trị Mác – Lênin

Website bài giảng Kinh tế chính trị Mác – Lênin của Trường Đại học Thủy lợi.  
Giao diện SPA (Single Page Application) thuần HTML/CSS/JS, deploy trực tiếp lên Vercel.

---

## 🚀 Hướng dẫn Upload lên GitHub và Deploy Vercel

### Bước 1: Khởi tạo Git repo (nếu chưa có)

Mở Terminal, `cd` vào thư mục này rồi chạy:

```bash
git init
git add .
git commit -m "feat: khởi tạo website bài giảng KTCT"
```

### Bước 2: FIX BRANCH (quan trọng!)

GitHub hiện dùng `main` làm branch mặc định, nhưng `git init` cũ có thể tạo `master`.  
Kiểm tra và đổi tên branch:

```bash
# Kiểm tra branch hiện tại
git branch

# Nếu thấy "master", đổi sang "main":
git branch -M main
```

### Bước 3: Kết nối với GitHub repo của bạn

```bash
# Thay YOUR_USERNAME và YOUR_REPO bằng tên thật
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Nếu đã có remote cũ, xóa rồi thêm lại:
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push lên GitHub
git push -u origin main
```

### Bước 4: Deploy lên Vercel

**Cách 1 – Qua Vercel Dashboard (khuyến nghị):**
1. Vào [vercel.com](https://vercel.com) → **New Project**
2. Import từ GitHub → chọn repo vừa push
3. Vercel tự nhận `index.html` → nhấn **Deploy**
4. Sau ~30 giây có link `https://your-project.vercel.app`

**Cách 2 – Vercel CLI:**
```bash
npm i -g vercel
vercel login
vercel --prod
```

---

## ⚠️ Lỗi branch thường gặp và cách sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Vercel không tìm thấy branch | Repo dùng `master`, Vercel tìm `main` | `git branch -M main && git push -u origin main` |
| Push bị từ chối | Remote đã có lịch sử khác | `git push -f origin main` (cẩn thận!) |
| `main` và `master` song song | Đã push lên cả 2 | Xóa branch cũ: `git push origin --delete master` |

---

## 📁 Cấu trúc dự án

```
├── index.html      # Toàn bộ website (SPA)
├── vercel.json     # Cấu hình Vercel deployment
├── .gitignore      # Bỏ qua file không cần thiết
└── README.md       # Tài liệu này
```

---

## ✏️ Thông tin

- **Tác giả:** Bộ môn Mác – Lênin, Khoa Luật và Lý luận chính trị, Trường Đại học Thủy lợi
- **Địa chỉ:** 175 Tây Sơn, Kim Liên, Hà Nội
- **Biên soạn:** 2020 · **Cập nhật:** 2025
