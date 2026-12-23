# Bài tập 3: Tăng cường bảo mật SSH

## 1. Tạo cặp SSH Key trên máy cá nhân (Windows PowerShell)
ssh-keygen -t ed25519 -C "deploy-staging-server" -f "$env:USERPROFILE\.ssh\id_ed25519_deploy"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_deploy.pub"

## 2. Cấu hình Public Key cho user deploy trên VPS
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

## 3. Cấu hình /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no

## 4. Kiểm tra cú pháp và khởi động lại dịch vụ SSH
sudo sshd -t
sudo systemctl restart ssh

## 5. Kiểm tra đăng nhập
# Đăng nhập bằng deploy với SSH Key:
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_deploy" deploy@4.216.234.196

# Thử đăng nhập bằng root (bị từ chối):
ssh root@4.216.234.196