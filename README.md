# Q-Day Check-in

Trang check-in toà nhà cho thành viên đội Q-Day (ĐỘI ĐỎ).

## Cách dùng

1. Bấm **Đăng nhập Microsoft** → tự động điền tên & email
2. Chọn toà nhà: **Deutsches Haus** hoặc **M-Plaza**
3. Bấm **Gửi check-in** → dữ liệu gửi sang Microsoft Form

## Cấu hình

### Microsoft Form
- Vào https://forms.office.com → **Nhóm mới** → **Biểu mẫu**
- Thêm 3 câu hỏi: **Họ và tên**, **Email**, **Toà nhà** (Lựa chọn: Deutsches Haus, M-Plaza)
- **Thu thập câu trả lời** → copy link `https://forms.office.com/r/xxx`

### Azure AD App
- Vào https://portal.azure.com → **App registrations** → **New registration**
- Tên: `Q-Day Check-in`, **Single tenant**
- **Redirect URI**: `Single-page application (SPA)` → URL GitHub Pages
- Vào **Overview** → copy **Client ID**, **Tenant ID**

## Local dev

```sh
cp config.local.example.js config.local.js
# Sửa config.local.js — điền giá trị thật
# Mở index.html trong trình duyệt
```

`config.local.js` đã trong `.gitignore`, không lo lộ secrets.

## Deploy (GitHub Actions)

### Thiết lập (1 lần)
1. Push repo lên GitHub
2. Vào **Settings → Secrets and variables → Actions**
3. Thêm 3 **Repository secrets**:

| Secret | Giá trị |
|--------|---------|
| `MS_FORM_URL` | `https://forms.office.com/r/xxx` |
| `MS_CLIENT_ID` | Client ID từ Azure AD |
| `MS_TENANT_ID` | Tenant ID từ Azure AD |

4. Vào **Settings → Pages** → Source: **GitHub Actions**
5. Push lên `main` → Actions tự động deploy

### Cấu trúc
- `.github/workflows/deploy.yml` — workflow thay secrets → deploy
- `index.html` — chứa placeholder `__MS_FORM_URL__`, `__MS_CLIENT_ID__`, `__MS_TENANT_ID__`
- `config.local.js` — override cho local dev (gitignored)
