# 3D魔方应用 - Docker部署指南

这是一个使用Three.js开发的3D魔方应用，支持鼠标拖拽操作、打乱、复原、撤销/重做等功能。

## 快速部署

### 方法一：使用Docker Compose（推荐）

1. **构建并启动应用**
   ```bash
   docker-compose up -d
   ```

2. **访问应用**
   打开浏览器访问：http://localhost:8080

3. **查看日志**
   ```bash
   docker-compose logs -f
   ```

4. **停止应用**
   ```bash
   docker-compose down
   ```

### 方法二：使用Docker命令

1. **构建镜像**
   ```bash
   docker build -t 3d-cube-app .
   ```

2. **运行容器**
   ```bash
   docker run -d -p 8080:80 --name cube-app 3d-cube-app
   ```

3. **访问应用**
   打开浏览器访问：http://localhost:8080

4. **停止容器**
   ```bash
   docker stop cube-app
   docker rm cube-app
   ```

## 服务器部署

### 在远程服务器上部署

1. **上传代码到服务器**
   ```bash
   scp -r . user@your-server:/path/to/app
   ```

2. **SSH连接到服务器**
   ```bash
   ssh user@your-server
   ```

3. **进入应用目录并启动**
   ```bash
   cd /path/to/app
   docker-compose up -d
   ```

4. **配置防火墙（如果需要）**
   ```bash
   sudo ufw allow 8080
   ```

5. **访问应用**
   通过服务器IP访问：http://your-server-ip:8080

### 使用Nginx反向代理（生产环境推荐）

1. **安装Nginx**
   ```bash
   sudo apt update
   sudo apt install nginx
   ```

2. **创建Nginx配置**
   ```bash
   sudo nano /etc/nginx/sites-available/cube-app
   ```

   添加以下配置：
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:8080;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
   ```

3. **启用站点**
   ```bash
   sudo ln -s /etc/nginx/sites-available/cube-app /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl reload nginx
   ```

## 功能特性

- 🎯 3D魔方交互操作
- 🎮 鼠标拖拽控制
- 🔄 打乱、复原功能
- ↩️ 撤销/重做操作
- ⚡ 转动速度调节
- 📱 移动设备支持
- 🎨 现代化UI设计

## 技术栈

- **前端**: HTML5, CSS3, JavaScript (ES6+)
- **3D引擎**: Three.js
- **容器化**: Docker, Nginx
- **部署**: Docker Compose

## 维护

### 查看应用状态
```bash
docker-compose ps
```

### 重启应用
```bash
docker-compose restart
```

### 更新应用
```bash
git pull
docker-compose down
docker-compose up -d --build
```

### 查看日志
```bash
docker-compose logs -f cube-app
```

## 故障排除

### 端口被占用
如果8080端口被占用，可以修改`docker-compose.yml`中的端口映射：
```yaml
ports:
  - "8081:80"  # 改为8081或其他可用端口
```

### 权限问题
如果遇到权限问题，确保Docker服务正在运行：
```bash
sudo systemctl status docker
sudo systemctl start docker
```

### 健康检查失败
如果健康检查失败，可以检查容器日志：
```bash
docker-compose logs cube-app
``` 