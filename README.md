[index.html](https://github.com/user-attachments/files/22464973/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>登录系统</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Microsoft YaHei', sans-serif;
        }
        
        body {
            background-color: #f5f5f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        
        .container {
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            width: 400px;
            max-width: 90%;
            padding: 2rem;
        }
        
        .form-container {
            display: none;
        }
        
        .form-container.active {
            display: block;
        }
        
        h2 {
            text-align: center;
            margin-bottom: 1.5rem;
            color: #333;
        }
        
        .input-group {
            margin-bottom: 1rem;
        }
        
        label {
            display: block;
            margin-bottom: 0.5rem;
            color: #555;
        }
        
        input {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 1rem;
        }
        
        button {
            width: 100%;
            padding: 0.75rem;
            background-color: #4a6cf7;
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 1rem;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: #3a56d7;
        }
        
        .switch-form {
            text-align: center;
            margin-top: 1rem;
        }
        
        .switch-form button {
            background: none;
            color: #4a6cf7;
            text-decoration: underline;
            padding: 0;
        }
        
        .switch-form button:hover {
            background: none;
            color: #3a56d7;
        }
        
        .message {
            margin-top: 1rem;
            padding: 0.75rem;
            border-radius: 4px;
            text-align: center;
            display: none;
        }
        
        .success {
            background-color: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        
        .error {
            background-color: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
        
        /* 欢迎页面样式 */
        .welcome-container {
            text-align: center;
        }
        
        .welcome-container h1 {
            color: #333;
            margin-bottom: 1rem;
        }
        
        .welcome-container p {
            color: #555;
            margin-bottom: 2rem;
        }
        
        .welcome-container button {
            width: auto;
            padding: 0.75rem 2rem;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- 登录表单 -->
        <div class="form-container active" id="login-form">
            <h2>用户登录</h2>
            <div class="input-group">
                <label for="login-username">用户名</label>
                <input type="text" id="login-username" placeholder="请输入用户名">
            </div>
            <div class="input-group">
                <label for="login-password">密码</label>
                <input type="password" id="login-password" placeholder="请输入密码">
            </div>
            <button id="login-button">登录</button>
            <div class="switch-form">
                <p>还没有账号？ <button id="show-register">立即注册</button></p>
            </div>
        </div>
        
        <!-- 注册表单 -->
        <div class="form-container" id="register-form">
            <h2>用户注册</h2>
            <div class="input-group">
                <label for="register-username">用户名</label>
                <input type="text" id="register-username" placeholder="请设置用户名">
            </div>
            <div class="input-group">
                <label for="register-email">邮箱</label>
                <input type="email" id="register-email" placeholder="请输入邮箱">
            </div>
            <div class="input-group">
                <label for="register-password">密码</label>
                <input type="password" id="register-password" placeholder="请设置密码">
            </div>
            <div class="input-group">
                <label for="register-confirm-password">确认密码</label>
                <input type="password" id="register-confirm-password" placeholder="请再次输入密码">
            </div>
            <button id="register-button">注册</button>
            <div class="switch-form">
                <p>已有账号？ <button id="show-login">返回登录</button></p>
            </div>
        </div>
        
        <!-- 登录成功后的欢迎页面 -->
        <div class="form-container" id="welcome-page">
            <div class="welcome-container">
                <h1>欢迎回来！</h1>
                <p id="welcome-message"></p>
                <button id="logout-button">退出登录</button>
            </div>
        </div>
        
        <!-- 消息提示 -->
        <div class="message" id="message"></div>
    </div>

    <script>
        // DOM元素
        const loginForm = document.getElementById('login-form');
        const registerForm = document.getElementById('register-form');
        const welcomePage = document.getElementById('welcome-page');
        const showRegisterBtn = document.getElementById('show-register');
        const showLoginBtn = document.getElementById('show-login');
        const loginBtn = document.getElementById('login-button');
        const registerBtn = document.getElementById('register-button');
        const logoutBtn = document.getElementById('logout-button');
        const messageElement = document.getElementById('message');
        const welcomeMessageElement = document.getElementById('welcome-message');
        
        // 模拟用户数据库
        let users = JSON.parse(localStorage.getItem('users')) || [];
        
        // 检查用户是否已登录
        const currentUser = JSON.parse(localStorage.getItem('currentUser'));
        if (currentUser) {
            showWelcomePage(currentUser.username);
        }
        
        // 显示消息
        function showMessage(text, type) {
            messageElement.textContent = text;
            messageElement.className = `message ${type}`;
            messageElement.style.display = 'block';
            
            setTimeout(() => {
                messageElement.style.display = 'none';
            }, 3000);
        }
        
        // 切换到注册表单
        showRegisterBtn.addEventListener('click', () => {
            loginForm.classList.remove('active');
            registerForm.classList.add('active');
            welcomePage.classList.remove('active');
        });
        
        // 切换到登录表单
        showLoginBtn.addEventListener('click', () => {
            registerForm.classList.remove('active');
            loginForm.classList.add('active');
            welcomePage.classList.remove('active');
        });
        
        // 登录功能
        loginBtn.addEventListener('click', () => {
            const username = document.getElementById('login-username').value;
            const password = document.getElementById('login-password').value;
            
            if (!username || !password) {
                showMessage('请输入用户名和密码', 'error');
                return;
            }
            
            // 检查用户是否存在
            const user = users.find(u => u.username === username && u.password === password);
            
            if (user) {
                showMessage('登录成功！', 'success');
                
                // 保存当前登录用户
                localStorage.setItem('currentUser', JSON.stringify(user));
                
                // 显示欢迎页面
                setTimeout(() => {
                    showWelcomePage(username);
                }, 1000);
            } else {
                showMessage('用户名或密码错误', 'error');
            }
        });
        
        // 注册功能
        registerBtn.addEventListener('click', () => {
            const username = document.getElementById('register-username').value;
            const email = document.getElementById('register-email').value;
            const password = document.getElementById('register-password').value;
            const confirmPassword = document.getElementById('register-confirm-password').value;
            
            // 验证输入
            if (!username || !email || !password) {
                showMessage('请填写所有必填字段', 'error');
                return;
            }
            
            if (password !== confirmPassword) {
                showMessage('两次输入的密码不一致', 'error');
                return;
            }
            
            // 检查用户名是否已存在
            if (users.find(u => u.username === username)) {
                showMessage('用户名已存在', 'error');
                return;
            }
            
            // 创建新用户
            const newUser = {
                username,
                email,
                password
            };
            
            // 保存用户
            users.push(newUser);
            localStorage.setItem('users', JSON.stringify(users));
            
            showMessage('注册成功！请登录', 'success');
            
            // 切换到登录表单
            setTimeout(() => {
                registerForm.classList.remove('active');
                loginForm.classList.add('active');
            }, 1500);
        });
        
        // 退出登录
        logoutBtn.addEventListener('click', () => {
            localStorage.removeItem('currentUser');
            welcomePage.classList.remove('active');
            loginForm.classList.add('active');
            showMessage('已退出登录', 'success');
        });
        
        // 显示欢迎页面
        function showWelcomePage(username) {
            loginForm.classList.remove('active');
            registerForm.classList.remove('active');
            welcomePage.classList.add('active');
            welcomeMessageElement.textContent = `你好，${username}！欢迎使用我们的系统。`;
        }
    </script>
</body>
</html>
