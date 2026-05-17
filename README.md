<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Chamber of Clouds - 2D Edition</title>
    <style>
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            /* Nền trời chuyển màu từ xanh đậm hoàng hôn sang xanh ngọc tinh tế */
            background: linear-gradient(135deg, #020f24 0%, #08203e 40%, #104f75 100%);
            overflow: hidden;
            position: relative;
        }

        /* Lớp phủ tạo chiều sâu không gian */
        .sky-glow {
            position: absolute;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 50% 80%, rgba(0, 180, 216, 0.25) 0%, transparent 70%);
            pointer-events: none;
            z-index: 1;
        }

        /* Khung chứa các cụm mây */
        .cloud-container {
            position: absolute;
            width: 100%;
            height: 100%;
            z-index: 2;
            pointer-events: none;
        }

        /* Định hình dải mây tinh xảo bằng shadow */
        .cloud-cluster {
            position: absolute;
            background: rgba(255, 255, 255, 0.4);
            filter: blur(40px); /* Làm nhòe cực mạnh để tạo độ bông xốp */
            border-radius: 50%;
            animation: float linear infinite;
        }

        /* Cụm mây trắng xanh đặc biệt */
        .cloud-blue {
            background: rgba(144, 224, 239, 0.35);
            box-shadow: 0 0 80px 40px rgba(0, 180, 216, 0.4);
        }

        .cloud-white {
            background: rgba(255, 255, 255, 0.45);
            box-shadow: 0 0 90px 45px rgba(255, 255, 255, 0.5);
        }

        /* Hiệu ứng mây trôi mượt mà từ phải qua trái */
        @keyframes float {
            0% {
                transform: translateX(120vw) scale(1);
            }
            50% {
                transform: translateX(50vw) scale(1.1) translateY(-20px);
            }
            100% {
                transform: translateX(-50vw) scale(1);
            }
        }
    </style>
</head>
<body>

    <div class="sky-glow"></div>
    <div class="cloud-container" id="clouds"></div>

    <script>
        const container = document.getElementById('clouds');
        
        // Cấu hình các tầng mây (Phần phức tạp được tính toán ngẫu nhiên tại đây)
        // Số lượng hạt ít hơn (30 dải mây lớn) nhưng độ phủ rộng nên nhìn vẫn rất dày đặc
        const cloudCount = 30; 

        for (let i = 0; i < cloudCount; i++) {
            const cloud = document.createElement('div');
            
            // Chia ngẫu nhiên mây trắng và mây ánh xanh
            const isBlue = Math.random() > 0.5;
            cloud.className = `cloud-cluster ${isBlue ? 'cloud-blue' : 'cloud-white'}`;
            
            // Kích thước mây khổng lồ tạo cảm giác tràn màn hình
            const size = Math.random() * 200 + 150; // từ 150px đến 350px
            cloud.style.width = `${size}px`;
            cloud.style.height = `${size * 0.6}px`; // Dáng mây hơi dẹt tự nhiên
            
            // Vị trí xuất hiện ngẫu nhiên theo chiều dọc màn hình
            cloud.style.top = `${Math.random() * 90 - 10}%`; 
            
            // Tốc độ trôi khác nhau giữa các tầng tạo hiệu ứng chiều sâu (Parallax)
            const duration = Math.random() * 40 + 30; // Từ 30 đến 70 giây để mây trôi thật chậm rầm rì
            cloud.style.animationDuration = `${duration}s`;
            
            // Độ trễ ngẫu nhiên để các đám mây không xuất hiện cùng một lúc
            cloud.style.animationDelay = `-${Math.random() * duration}s`;
            
            // Độ mờ đục ngẫu nhiên tạo dải mây mỏng dày xen kẽ
            cloud.style.opacity = Math.random() * 0.7 + 0.3;

            container.appendChild(cloud);
        }
    </script>
</body>
</html>
