# Sử dụng image Ubuntu 22.04 làm nền
FROM ubuntu:22.04

# Cài đặt các gói cần thiết: sudo, openssh-server và các công cụ mạng
RUN apt-get update && apt-get install -y \
    sudo \
    openssh-server \
    net-tools \
    && rm -rf /var/lib/apt/lists/*

# Tạo user mới tên là "user" với mật khẩu là "1234" và thêm vào group sudo
RUN useradd -m -s /bin/bash user && \
    echo "user:1234" | chpasswd && \
    adduser user sudo

# Cấu hình SSH server
RUN echo "root:1234" | chpasswd  # <-- THÊM DÒNG NÀY
RUN mkdir /var/run/sshd
# Cho phép user "root" đăng nhập qua SSH (tùy chọn nhưng tiện lợi cho việc cài đặt ban đầu)
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

# Mở port 22 cho SSH
EXPOSE 22

# Lệnh sẽ được chạy khi container khởi động (khởi động SSH server)
CMD ["/usr/sbin/sshd", "-D"]
