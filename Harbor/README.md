# HƯỚNG DẪN TRIỂN KHAI HARBOR PRIVATE CONTAINER REGISTRY

* **Phiên bản:** Harbor `v2.15.5`
* **Hệ điều hành:** Ubuntu Server
* **Phương thức cài đặt:** Docker Compose – Online Installer
* **Mô hình:** Private Container Registry

---

## MỤC LỤC

 1. [Tổng quan kiến trúc](#1-t%E1%BB%95ng-quan-ki%E1%BA%BFn-tr%C3%BAc)
 2. [Phần I: Cài đặt Harbor Server](#ph%E1%BA%A7n-i-c%C3%A0i-%C4%91%E1%BA%B7t-harbor-server)
 3. [Phần II: Tạo User và Project](#ph%E1%BA%A7n-ii-t%E1%BA%A1o-user-v%C3%A0-project)
 4. [Phần III: Cấu hình Docker Client](#ph%E1%BA%A7n-iii-c%E1%BA%A5u-h%C3%ACnh-docker-client)
 5. [Phần IV: Push Docker Image lên Harbor](#ph%E1%BA%A7n-iv-push-docker-image-l%C3%AAn-harbor)
 6. [Phần V: Troubleshooting](#ph%E1%BA%A7n-v-troubleshooting)
 7. [Phần VI: Các lệnh quản trị thường dùng](#ph%E1%BA%A7n-vi-c%C3%A1c-l%E1%BB%87nh-qu%E1%BA%A3n-tr%E1%BB%8B-th%C6%B0%E1%BB%9Dng-d%C3%B9ng)
 8. [Phần VII: Tổng hợp quy trình Push/Pull](#ph%E1%BA%A7n-vii-t%E1%BB%95ng-h%E1%BB%A3p-quy-tr%C3%ACnh-pushpull)
 9. [Phần VIII: Khuyến nghị Production](#ph%E1%BA%A7n-viii-khuy%E1%BA%BFn-ngh%E1%BB%8B-production)
10. [Phụ lục & Kết luận](#ph%E1%BB%A5-l%E1%BB%A5c--k%E1%BA%BFt-lu%E1%BA%ADn)

---

## 1. Tổng quan kiến trúc

### 1.1. Thông tin hệ thống

| Thành phần | Thông tin |
| :--- | :--- |
| **Harbor Server** | `172.31.1.41` |
| **Hostname** | `172.31.1.41` |
| **Harbor Version** | `v2.15.5` |
| **Installation** | Online Installer |
| **Docker Compose** | Docker Compose v2 |
| **Protocol** | HTTP |
| **HTTP Port** | `80` |
| **Project** | `iptv-core` |
| **User** | `developer` |
| **Repository** | `iptv_core` |
| **Image Tag** | `latest` |

### 1.2. Mô hình triển khai

```text
                 Developer / CI-CD
                        |
                        | (Docker Login / Push)
                        v
              +-------------------+
              |   Harbor Server   |
              |   172.31.1.41     |
              |   HTTP : 80       |
              +-------------------+
                        |
                        | (Project: iptv-core)
                        v
              +-------------------+
              |    Repository     |
              |    iptv_core      |
              |    Tag: latest    |
              +-------------------+
```

---

## PHẦN I. CÀI ĐẶT HARBOR SERVER

### 2. Cài đặt Docker

Cập nhật hệ thống Ubuntu và cài đặt các gói phụ thuộc:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl wget gnupg
```

Cài đặt Docker Engine và kích hoạt dịch vụ:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker
```

Kiểm tra phiên bản:

```bash
docker --version
docker compose version
```

### 3. Download Harbor Online Installer

Tạo thư mục (nếu chưa có) và tải gói cài đặt Harbor `v2.15.5` cùng file chữ ký:

```bash
mkdir -p /home/harbor && cd /home/harbor

# Tải bộ cài đặt Online
wget https://github.com/goharbor/harbor/releases/download/v2.15.5/harbor-online-installer-v2.15.5.tgz

# Tải file chữ ký xác thực
wget https://github.com/goharbor/harbor/releases/download/v2.15.5/harbor-online-installer-v2.15.5.tgz.sigstore.json

# Kiểm tra file đã tải
ls -lh
```

> **Lưu ý về xác minh chữ ký:** Không sử dụng lệnh `gpg --verify harbor-online-installer-v2.15.5.tgz` vì đây là file nén cài đặt, không phải chữ ký OpenPGP. Harbor sử dụng **Sigstore/Cosign** cho quy trình xác minh release.

### 4. Giải nén Harbor

```bash
tar -xzvf harbor-online-installer-v2.15.5.tgz
cd /home/harbor/harbor
```

Cấu trúc thư mục sau khi giải nén:

```text
harbor/
├── harbor.yml.tmpl
├── install.sh
├── prepare
├── common.sh
└── ...
```

> **Lưu ý:** Script cài đặt chính thức của Harbor là `install.sh` (không phải `harbor.sh`).

### 5. Cấu hình Harbor

Sao chép file cấu hình mẫu và tiến hành chỉnh sửa:

```bash
cp harbor.yml.tmpl harbor.yml
nano harbor.yml
```

Cập nhật các thông số quan trọng sau trong `harbor.yml`:

* **5.1. Hostname:**

  ```yaml
  hostname: 172.31.1.41
  ```

* **5.2. Cấu hình HTTP (dành cho môi trường Lab):**

  ```yaml
  http:
    port: 80
  
  # Comment toàn bộ phần HTTPS nếu chưa có SSL certificate
  # https:
  #   port: 443
  #   certificate: /data/cert/server.crt
  #   private_key: /data/cert/server.key
  ```

* **5.3. Mật khẩu quản trị:**

  ```yaml
  harbor_admin_password: YourStrongPassword123!
  ```

  *(Thay thế bằng mật khẩu mạnh của bạn)*

* **5.4. Database:** Giữ nguyên các thông số mặc định hoặc thay đổi password theo chính sách bảo mật.

* **5.5. Data volume:**

  ```yaml
  data_volume: /data
  ```

Lưu file cấu hình (`Ctrl + O` -> `Enter` -> `Ctrl + X`).

### 6. Cài đặt Harbor

Chạy script cài đặt kèm Trivy (công cụ quét lỗ hổng bảo mật cho image):

```bash
cd /home/harbor/harbor
./install.sh --with-trivy
```

*(Hệ thống sẽ tự động tải các Docker images cần thiết và khởi chạy các container).*

#### Một số lỗi thường gặp khi cài đặt và cách xử lý:

1. **Lỗi: `Please specify hostname`**
   * **Nguyên nhân:** Chưa khai báo `hostname` trong file `harbor.yml`.
   * **Khắc phục:** Bỏ comment và điền `hostname: 172.31.1.41`.
2. **Lỗi: `The protocol is https but attribute ssl_cert is not set`**
   * **Nguyên nhân:** Harbor vẫn đang bật cấu hình HTTPS mặc định nhưng thiếu chứng chỉ SSL.
   * **Khắc phục:** Comment toàn bộ block `https:` và chỉ giữ lại cấu hình `http:`.
3. **Lỗi: `harbor-online-installer-v.tgz: Cannot open`**
   * **Nguyên nhân:** Script tự viết gọi sai tên file cài đặt.
   * **Khắc phục:** Đảm bảo tên file chính xác là `harbor-online-installer-v2.15.5.tgz`.

### 7. Kiểm tra trạng thái Harbor

```bash
# Kiểm tra các container đang chạy
docker compose ps

# Xem logs hệ thống
docker compose logs -f

# Kiểm tra dịch vụ Docker
systemctl status docker
```

Truy cập giao diện quản trị Web UI tại: `http://172.31.1.41`

* **Username:** `admin`
* **Password:** Giá trị đã cấu hình ở `harbor_admin_password`

---

## PHẦN II. TẠO USER VÀ PROJECT

### 8. Tạo Project `iptv-core`

1. Đăng nhập Harbor Web UI bằng tài khoản `admin`.
2. Chọn **Projects** -> **NEW PROJECT**.
3. Nhập **Project Name:** `iptv-core`.
4. Chọn **Access Level:** `Private` -> Nhấn **OK**.
5. Đường dẫn Project sẽ có dạng: `172.31.1.41/iptv-core`.

### 9. Tạo User `developer`

1. Điều hướng tới: **Administration** -> **Users** -> **NEW USER**.
2. Điền thông tin người dùng:

| Trường | Giá trị |
| :--- | :--- |
| **Username** | `developer` |
| **Email** | `developer@example.com` |
| **Full Name** | `DevOps Developer` |
| **Password** | `StrongPassword` |
| **Confirm Password** | `StrongPassword` |

3. Nhấn **OK** để hoàn tất.

### 10. Phân quyền User vào Project

1. Điều hướng tới: **Projects** -> **iptv-core** -> **Members**.
2. Chọn **ADD MEMBER** và cấu hình:
   * **Username:** `developer`
   * **Role:** `Developer` *(Cho phép quyền push và pull image trong project này)*.

---

## PHẦN III. CẤU HÌNH DOCKER CLIENT

### 11. Cấu hình Insecure Registry trên máy Core

Trên máy client (`[root@core ~]#`), do Harbor đang chạy qua giao thức HTTP (không có SSL), bạn cần khai báo `insecure-registries` cho Docker daemon.

#### 11.1. Cập nhật file `/etc/docker/daemon.json`

Kiểm tra file cấu hình hiện tại:

```bash
cat /etc/docker/daemon.json
```

Nếu file chưa tồn tại, tạo mới với nội dung sau:

```bash
mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<'EOF'
{
  "insecure-registries": [
    "172.31.1.41"
  ]
}
EOF
```

> **Lưu ý:** Nếu file `daemon.json` đã tồn tại và có sẵn cấu hình khác, hãy mở file bằng `nano` và bổ sung thêm key `"insecure-registries"` thay vì ghi đè toàn bộ file.

#### 11.2. Khởi động lại Docker

```bash
systemctl restart docker
systemctl status docker

# Xác nhận Docker đã nhận cấu hình Insecure Registry
docker info | grep -A 10 "Insecure Registries"
```

*Kết quả trả về phải hiển thị địa chỉ `172.31.1.41`.*

---

## PHẦN IV. PUSH DOCKER IMAGE LÊN HARBOR

### 12. Kiểm tra Docker Image hiện có

Trên máy Core, liệt kê danh sách image:

```bash
docker images
```

Giả sử ta có image nguồn: `localhost:5000/iptv_core:latest` (dung lượng \~2.24 GB).

### 13. Docker Login vào Harbor

```bash
docker login 172.31.1.41
```

Nhập `Username: developer` và mật khẩu tương ứng. Kết quả hiển thị `Login Succeeded` là thành công.

*(Nếu gặp lỗi credential cũ, chạy `docker logout 172.31.1.41` trước khi login lại).*

### 14. Tag Image theo chuẩn Harbor

Docker yêu cầu định dạng tag: `REGISTRY/PROJECT/REPOSITORY:TAG`

```bash
docker tag localhost:5000/iptv_core:latest 172.31.1.41/iptv-core/iptv_core:latest
```

Kiểm tra lại danh sách image:

```bash
docker images | grep iptv_core
```

> **Lưu ý:** Lệnh `docker tag` chỉ tạo thêm một tên tham chiếu (alias) trỏ tới image gốc, không làm nhân đôi dung lượng ổ cứng.

### 15. Push Image lên Harbor

```bash
docker push 172.31.1.41/iptv-core/iptv_core:latest
```

Quá trình upload các layer (khoảng 2.24 GB) sẽ diễn ra. Khi hoàn tất sẽ hiển thị thông báo `latest: pushed`.

### 16. Kiểm tra Image trên giao diện Web

Truy cập `http://172.31.1.41` -> **Projects** -> **iptv-core** -> **Repositories** -> **iptv_core**. Bạn sẽ thấy tag `latest` đã xuất hiện với đường dẫn đầy đủ là: `172.31.1.41/iptv-core/iptv_core:latest`

---

## PHẦN V. TROUBLESHOOTING

### 17. Lỗi `401 Unauthorized`

* **Triệu chứng:** `unexpected status from HEAD request: 401 Unauthorized`
* **Nguyên nhân:** Chưa login, lưu nhầm credential cũ, user chưa được gán vào project, thiếu quyền `Developer`, hoặc gõ sai tên project/repository.
* **Khắc phục:**
  1. Đăng xuất và đăng nhập lại:

     ```bash
     docker logout 172.31.1.41
     docker login 172.31.1.41
     ```
  2. Kiểm tra lại trên Web UI xem user `developer` đã có trong tab **Members** của project `iptv-core` với quyền `Developer` chưa.
  3. Đối chiếu kỹ đường dẫn push: `172.31.1.41/iptv-core/iptv_core:latest` (lưu ý dấu gạch ngang `-` ở tên project và dấu gạch dưới `_` ở tên repository).

### 18. Lỗi `server gave HTTP response to HTTPS client`

* **Nguyên nhân:** Docker client mặc định kết nối qua HTTPS nhưng Harbor đang chạy HTTP.
* **Khắc phục:** Kiểm tra lại cấu hình `"insecure-registries": ["172.31.1.41"]` trong `/etc/docker/daemon.json` và chạy `systemctl restart docker`.

### 19. Kiểm tra kết nối Harbor Registry API

```bash
curl -i http://172.31.1.41/v2/
```

> **Lưu ý:** Nếu API trả về mã `HTTP 401` kèm header `WWW-Authenticate` khi chưa truyền thông tin xác thực, đây là **hành vi hoàn toàn bình thường** của chuẩn Docker Registry V2 API, không phải lỗi hệ thống.

---

## PHẦN VI. CÁC LỆNH QUẢN TRỊ THƯỜNG DÙNG

### 20. Quản lý vòng đời Harbor

Di chuyển vào thư mục cài đặt (`/home/harbor/harbor`) trước khi thực hiện các lệnh sau:

```bash
cd /home/harbor/harbor

# Xem trạng thái các container
docker compose ps

# Xem logs toàn bộ hệ thống (real-time)
docker compose logs -f

# Xem logs riêng một service (ví dụ: core)
docker compose logs -f core

# Khởi động / Dừng / Khởi động lại Harbor
docker compose start
docker compose stop
docker compose restart
```

> **Cảnh báo:** Tuyệt đối **không** chạy lệnh `docker compose down -v` tùy tiện vì tham số `-v` có thể làm mất dữ liệu volume nếu cấu hình không chuẩn.

---

## PHẦN VII. TỔNG HỢP QUY TRÌNH PUSH/PULL

### 21. Quy trình Push Image (Trên máy Build / Core)

```bash
# 1. Đăng nhập vào Harbor
docker login 172.31.1.41

# 2. Đánh tag cho image
docker tag localhost:5000/iptv_core:latest 172.31.1.41/iptv-core/iptv_core:latest

# 3. Đẩy image lên Registry
docker push 172.31.1.41/iptv-core/iptv_core:latest
```

### 22. Quy trình Pull Image (Trên máy Server triển khai)

*(Lưu ý: Máy đích cũng cần cấu hình `insecure-registries` nếu dùng HTTP)*

```bash
# 1. Đăng nhập vào Harbor
docker login 172.31.1.41

# 2. Tải image về máy
docker pull 172.31.1.41/iptv-core/iptv_core:latest
```

---

## PHẦN VIII. KHUYẾN NGHỊ PRODUCTION

Cấu hình hiện tại phù hợp cho môi trường Lab hoặc mạng nội bộ cô lập. Trước khi đưa vào vận hành **Production**, cần thực hiện các nâng cấp sau:

* **Bảo mật kết nối:** Chuyển từ HTTP sang **HTTPS** sử dụng chứng chỉ SSL/TLS hợp lệ.
* **Tự động hóa CI/CD:** Sử dụng **Robot Account** cho Jenkins/GitLab CI thay vì dùng tài khoản cá nhân hay tài khoản `admin`.
* **Sao lưu:** Thiết lập lịch backup định kỳ cho Database và thư mục lưu trữ `/data`.
* **Quản lý dung lượng:** Cấu hình **Retention Policy** để tự động dọn dẹp các image tag cũ, đồng thời giám sát dung lượng phân vùng `/data`.
* **Bảo mật Image:** Kích hoạt quét lỗ hổng tự động (Vulnerability Scanning với Trivy) khi push image.
* **Phân quyền:** Áp dụng chặt chẽ nguyên tắc đặc quyền tối thiểu (Least Privilege RBAC).
* **Dự phòng:** Cấu hình **Image Replication** nếu hệ thống có nhiều cụm Registry ở các site khác nhau.

---

## PHỤ LỤC & KẾT LUẬN

### Bảng tổng hợp thông số hệ thống

| Hạng mục | Giá trị |
| :--- | :--- |
| **Harbor IP** | `172.31.1.41` |
| **Harbor Version** | `v2.15.5` |
| **Protocol / Port** | `HTTP` / `80` |
| **Admin Account** | `admin` |
| **Developer User** | `developer` |
| **Project** | `iptv-core` |
| **Repository** | `iptv_core` |
| **Tag** | `latest` |
| **Full Image Path** | `172.31.1.41/iptv-core/iptv_core:latest` |
| **Client Host** | `core` |
| **Original Image** | `localhost:5000/iptv_core:latest` |

### Tài liệu tham khảo chính thức

* [Harbor Documentation](https://goharbor.io/docs/)
* [Harbor Releases (GitHub)](https://github.com/goharbor/harbor/releases)
* [Harbor Installation & Configuration Guide](https://goharbor.io/docs/main/install-config/)

### Luồng hoạt động tổng quát

```text
Docker Build ──> Docker Tag ──> Docker Login ──> Docker Push ──> Harbor Registry (iptv-core/iptv_core:latest)
```
