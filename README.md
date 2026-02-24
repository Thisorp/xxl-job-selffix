

# 🚀 Hướng Dẫn Build & Chạy XXL-JOB (Local + Docker Compose)

## 1️⃣ Cài JDK 17 và cấu hình `JAVA_HOME`

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk
```

Chọn Java 17 làm mặc định:

```bash
sudo update-alternatives --set java /usr/lib/jvm/java-17-openjdk-amd64/bin/java
sudo update-alternatives --set javac /usr/lib/jvm/java-17-openjdk-amd64/bin/javac
```

Cấu hình biến môi trường:

```bash
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

Kiểm tra:

```bash
java -version
javac -version
echo $JAVA_HOME
```

---

## 2️⃣ Cài Maven

```bash
sudo apt update
sudo apt install -y maven
mvn -v
```

---

## 3️⃣ Build JAR/WAR bằng Maven (BẮT BUỘC trước khi Docker build)

Tại thư mục root project:

```bash
cd ~/xxl-job
mvn clean package -Dmaven.test.skip=true
```

### 🔧 Nếu gặp lỗi `maven-javadoc-plugin` (JAVA_HOME)

Build nhanh bằng cách skip javadoc:

```bash
mvn clean package -Dmaven.test.skip=true -Dmaven.javadoc.skip=true
```

Resume từ module lỗi (nếu cần):

```bash
mvn package -Dmaven.test.skip=true -Dmaven.javadoc.skip=true -rf :xxl-job-core
```

---

### 📦 Sau khi build thành công, sẽ có artifact:

* `~/xxl-job/xxl-job-admin/target/*.jar` hoặc `*.war`
* `~/xxl-job/xxl-job-executor-samples/xxl-job-executor-sample-springboot/target/*.jar`

> Dockerfile của Admin và Executor sẽ copy các artifact này khi chạy:
>
> ```bash
> docker compose up --build
> ```

---

# 🐳 Cài Docker & Docker Compose v2 (Ubuntu 24.04 noble)

## 4️⃣ Thêm Docker Official Repository

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu noble stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

---

## 5️⃣ Cài Docker Engine + Compose v2

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## 6️⃣ Enable Docker Service

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Thêm quyền cho user:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

## 7️⃣ Kiểm tra cài đặt

```bash
docker --version
docker compose version
```

Kết quả mong đợi:

```text
Docker version 26+ (hoặc mới hơn)
Docker Compose version v2.x.x
```

---

# 🎯 Tổng Quan Flow Build

```text
Cài JDK → Cài Maven → Build JAR → Cài Docker → Docker Compose up --build
```
🚀 11️⃣ Chạy Docker Compose
cd ~/xxl-job/docker
docker compose up -d --build
🔍 12️⃣ Kiểm Tra Trạng Thái Container
docker compose ps

Bạn sẽ thấy:

xxl-job-mysql → healthy

xxl-job-admin → Up

xxl-job-executor-sample-springboot → Up

📜 13️⃣ Xem Log Nếu Cần
docker compose logs -f mysql
docker compose logs -f xxl-job-admin
docker compose logs -f xxl-job-executor-sample-springboot
🌐 14️⃣ Truy Cập Admin UI

Mở trình duyệt:

http://<server-ip>:8080/xxl-job-admin
---


