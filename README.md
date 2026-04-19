# Fitness App - Ứng dụng Tập luyện và Nhận diện Tư thế

## Tổng quan

Đây là một hệ thống ứng dụng fitness toàn diện bao gồm ứng dụng di động, trang quản trị web, và backend API với tích hợp trí tuệ nhân tạo cho nhận diện tư thế. Dự án được phát triển để hỗ trợ người dùng theo dõi và cải thiện kỹ thuật tập luyện thông qua phân tích tư thế thời gian thực.

## Kiến trúc hệ thống

### 🏗️ Cấu trúc dự án

```
fitness-app/
├── admin-web/          # Trang quản trị web (React + Vite)
├── backend/           # API server (Node.js + MySQL + TensorFlow)
├── fitness-app/       # Ứng dụng di động (React Native)
├── PoseRAC/          # Model ML cho nhận diện tư thế
├── Yoga-Posture-Detection-using-Mediapipe/  # Model yoga detection
└── uploads/          # Thư mục lưu trữ file upload
```

### 📱 Các thành phần chính

#### 1. Ứng dụng di động (fitness-app)

- **Công nghệ**: React Native + Expo
- **Tính năng chính**:
  - Nhận diện tư thế thời gian thực
  - Theo dõi tiến độ tập luyện
  - Quản lý kế hoạch tập
  - Phân tích dinh dưỡng
  - Thông báo nhắc nhở

#### 2. Trang quản trị web (admin-web)

- **Công nghệ**: React + Vite
- **Tính năng chính**:
  - Quản lý người dùng
  - Quản lý bài tập và chương trình tập
  - Thống kê hệ thống
  - Cấu hình hệ thống

#### 3. Backend API (backend)

- **Công nghệ**: Node.js + Express + MySQL + Sequelize
- **Tính năng chính**:
  - API RESTful cho tất cả chức năng
  - Tích hợp AI/ML cho phân tích tư thế
  - Quản lý database
  - Xử lý file upload
  - WebSocket cho thời gian thực

#### 4. Models Machine Learning

- **PoseRAC**: Model nhận diện tư thế nâng cao
- **Yoga Detection**: Model chuyên biệt cho yoga postures
- **Công nghệ**: Python + TensorFlow/PyTorch + MediaPipe

## 🚀 Cài đặt và chạy

### Yêu cầu hệ thống

- Node.js >= 18
- MySQL >= 8
- Python 3.8+ (cho ML models)
- React Native development environment

### 1. Cài đặt Backend

```bash
cd backend
npm install
# Tạo file .env (sao chép từ env.example)
npm run dev
```

### 2. Cài đặt Admin Web

```bash
cd admin-web
npm install
# Tạo file .env
npm run dev
```

### 3. Cài đặt Mobile App

```bash
cd fitness-app
npm install
# Cấu hình .env
npm start
```

### 4. Cài đặt ML Models (tùy chọn)

```bash
# PoseRAC
cd PoseRAC
pip install -r requirements.txt

# Yoga Detection
cd Yoga-Posture-Detection-using-Mediapipe
pip install -r requirements.txt
```

## ⚙️ Cấu hình Database

1. Tạo database MySQL: `fitness_app`
2. Chạy migration:

```bash
cd backend
node runMigration.js
```

3. Seed data (tùy chọn):

```bash
node seedData.js
```

## 🔧 API Endpoints chính

### Authentication

- `POST /api/auth/login` - Đăng nhập
- `POST /api/auth/register` - Đăng ký

### Pose Analysis

- `POST /api/pose/evaluate` - Đánh giá tư thế
- `GET /api/pose/history` - Lịch sử đánh giá

### User Management

- `GET /api/users` - Danh sách người dùng
- `PUT /api/users/:id` - Cập nhật thông tin

### Workouts

- `GET /api/workouts` - Danh sách bài tập
- `POST /api/workouts` - Tạo bài tập mới

## 🤖 Tính năng AI/ML

### Nhận diện tư thế

- Sử dụng MoveNet và MediaPipe
- Phân tích góc khớp thời gian thực
- Đánh giá độ chính xác của tư thế
- Hỗ trợ nhiều bài tập: squat, plank, yoga poses

### Phân tích video

- Upload video để phân tích
- Phát hiện lỗi tư thế
- Gợi ý cải thiện

## 📊 Dashboard và Thống kê

- Thống kê người dùng hoạt động
- Báo cáo tiến độ tập luyện
- Phân tích hiệu suất
- Quản lý nội dung bài tập

## 🔒 Bảo mật

- JWT Authentication
- Role-based access control (User/Admin)
- Validation input
- Bảo mật API endpoints

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test

# Mobile app tests
cd fitness-app
npm test
```

## 📝 Scripts hữu ích

```bash
# Tạo admin user
cd backend
node scripts/create-admin.js

# Reset database
node scripts/run-migration.js

# Check admin privileges
node scripts/check-admin.js
```

## 🤝 Đóng góp

1. Fork dự án
2. Tạo feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Tạo Pull Request

## 📄 License

Dự án này được phân phối dưới giấy phép MIT.

## 👥 Tác giả

- **Tên tác giả**: [Tên của bạn]
- **Email**: [Email của bạn]
- **GitHub**: [Link GitHub]

## 🙏 Lời cảm ơn

- TensorFlow.js team cho thư viện ML
- React Native community
- MediaPipe cho pose detection
- MySQL cho database

---

_Được phát triển với ❤️ cho cộng đồng fitness_</content>
<parameter name="filePath">d:\doanchuyennganh2\DoAnChuyenNganh2\README.md
