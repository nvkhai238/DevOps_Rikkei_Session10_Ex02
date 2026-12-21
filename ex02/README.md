# Bài tập 2: Tạo user deploy và cài đặt Docker

Mục tiêu: không dùng `root` để triển khai ứng dụng. Tạo user `deploy` có quyền sudo, cài Docker Engine và Docker Compose plugin, cho `deploy` chạy Docker không cần sudo.

VPS dùng tiếp từ Bài 1: `staging-vps`, Ubuntu 22.04.5 LTS, IP `192.168.122.50` (máy ảo KVM, xem repo `DevOps_Rikkei_Session10_Ex01`).

## Các file

| File | Nội dung |
|---|---|
| `commands.txt` | Danh sách các lệnh Linux đã thực thi, theo thứ tự |
| `run-output.txt` | Output thật khi chạy các lệnh trên VPS |
| `setup_deploy_docker.png` | Ảnh terminal khi tạo user và cài Docker bằng root |
| `docker_version_deploy.png` | Ảnh `docker --version` chạy dưới quyền user `deploy` |

## Các bước

```mermaid
flowchart TD
    A["ssh root@192.168.122.50"] --> B["adduser deploy<br/>passwd deploy"]
    B --> C["usermod -aG sudo deploy"]
    C --> D["Thêm GPG key + apt repo<br/>download.docker.com"]
    D --> E["apt-get install docker-ce docker-ce-cli<br/>containerd.io docker-buildx-plugin<br/>docker-compose-plugin"]
    E --> F["usermod -aG docker deploy"]
    F --> G["ssh deploy@192.168.122.50<br/>docker --version"]
    classDef g fill:#f1f5f9,stroke:#475569,color:#0f172a
    class A,B,C,D,E,F,G g
```

1. **Tạo user deploy có sudo**

   ```bash
   adduser --disabled-password --gecos "" deploy
   passwd deploy
   usermod -aG sudo deploy
   ```

   Trên Ubuntu, group `sudo` đã được cấp `ALL=(ALL:ALL) ALL` trong `/etc/sudoers`, nên chỉ cần thêm user vào group, không phải sửa file sudoers. Giữ yêu cầu nhập mật khẩu khi sudo (không dùng `NOPASSWD`): nếu lộ phiên SSH của deploy thì kẻ tấn công vẫn chưa có quyền root ngay.

2. **Cài Docker Engine + Compose plugin** theo hướng dẫn chính thức của Docker (repo `download.docker.com`, không dùng gói `docker.io` của Ubuntu vì cũ hơn và không có Compose v2 plugin):

   ```bash
   install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
   echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu jammy stable" \
     > /etc/apt/sources.list.d/docker.list
   apt-get update
   apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

   `signed-by` giới hạn key GPG của Docker chỉ dùng cho repo này.

3. **Thêm deploy vào group docker**

   ```bash
   usermod -aG docker deploy
   ```

   Group mới chỉ có hiệu lực ở phiên đăng nhập sau, nên kiểm tra bằng cách SSH lại với user `deploy`.

   Lưu ý bảo mật: thành viên group `docker` điều khiển được Docker daemon (chạy bằng root), nên quyền này tương đương root. Chỉ cấp cho user dùng để triển khai.

## Kết quả

| Kiểm tra | Kết quả |
|---|---|
| `id deploy` | `groups=1001(deploy),27(sudo),998(docker)` |
| `docker --version` (user deploy) | `Docker version 29.10.2, build 57d3ebd` |
| `docker compose version` | `Docker Compose version v5.8.1` |
| `docker run --rm hello-world` (không sudo) | `Hello from Docker!` |

![docker --version dưới quyền deploy](docker_version_deploy.png)

Quá trình tạo user và cài đặt bằng root:

![Cài đặt](setup_deploy_docker.png)

Mật khẩu của `deploy` được sinh ngẫu nhiên và chỉ lưu trên máy cá nhân, không có trong repo.
