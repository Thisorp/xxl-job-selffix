2. Cài JDK 17 và cấu hình JAVA_HOME
sudo apt update
sudo apt install -y openjdk-17-jdk

Chọn mặc định java/javac về 17:

sudo update-alternatives --set java /usr/lib/jvm/java-17-openjdk-amd64/bin/java
sudo update-alternatives --set javac /usr/lib/jvm/java-17-openjdk-amd64/bin/javac

Set JAVA_HOME:

echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

3. Cài Maven
sudo apt update
sudo apt install -y maven
mvn -v

Sau khi có compose:

docker compose version

Cho user chạy docker không cần sudo:

sudo usermod -aG docker $USER
newgrp docker
