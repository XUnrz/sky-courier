# 光遇代跑平台

基于Flask的光遇代跑委托平台

---

关于设计
- 具备的功能
  1. 用户注册/登录
  2. 任务列表
  3. 任务详情（控制台）
  4. 任务在线预览
  5. 设置（管理员组）
     1. 账号管理
     2. 任务管理
     3. 配置
     4. 虚拟手机
     5. 统计
- 关于功能实现
  暂时的想法是通过adb控制虚拟手机，然后实时回传画面到网页，提供预览
  用户安全使用flask-security
  任务创建只能由管理员创建，另外通过点数来下单
  点数获取方式：通过商店购买（另一个方案是兑换码，由管理员创建，用户使用）
  opencv进行图像识别来完成更高级的（必须要人工干预的）跑图任务


## 文件结构
```text
sky-courier/
├── README.md # 项目描述
├── requirements.txt # 依赖包
├── LICENSE # 许可证
├── .venv # 虚拟环境(开发环境)
├── .gitignore # git忽略文件
├── config.py # 配置文件
├── run.py # 主程序
├── wsgi.py # wsgi文件
├── app/
│   ├── __init__.py
│   ├── models.py
│   ├── forms.py
│   ├── extensions.py
│   ├── utils.py
│   ├── errors.py
│   ├── tasks.py
│   ├── blueprints/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── main.py
│   │   ├── orders.py
│   │   ├── services.py
│   │   ├── admin.py
│   │   └── automation.py
│   ├── automation/
│   │   ├── __init__.py
│   │   ├── core.py
│   │   ├── controller.py
│   │   ├── monitor.py
│   │   ├── scheduler.py
│   │   ├── recognizer.py
│   │   └── config/
│   │       ├── __init__.py
│   │       ├── positions.py
│   │       └── templates/
│   │           ├── login_button.png
│   │           └── ...
│   ├── templates/
│   │   ├── base.html
│   │   ├── index.html
│   │   ├── auth/
│   │   │   ├── login.html
│   │   │   └── register.html
│   │   ├── orders/
│   │   │   ├── list.html
│   │   │   ├── detail.html
│   │   │   └── create.html
│   │   ├── services/
│   │   │   └── catalog.html
│   │   ├── dashboard/
│   │   │   ├── customer.html
│   │   │   └── admin.html
│   │   ├── admin/
│   │   │   ├── devices.html
│   │   │   ├── orders.html
│   │   │   └── services.html
│   │   └── errors/
│   │       ├── 404.html
│   │       └── 500.html
│   ├── static/
│   │   ├── css/
│   │   │   ├── main.css
│   │   │   ├── dashboard.css
│   │   │   └── admin.css
│   │   ├── js/
│   │   │   ├── main.js
│   │   │   ├── orders.js
│   │   │   └── admin.js
│   │   ├── images/
│   │   │   ├── logo.png
│   │   │   └── services/
│   │   └── fonts/
│   └── api/
│       ├── __init__.py
│       ├── v1/
│       │   ├── __init__.py
│       │   ├── auth.py
│       │   ├── orders.py
│       │   ├── services.py
│       │   ├── automation.py
│       │   └── admin.py
│       └── schemas.py
├── migrations/
├── logs/
│   ├── app.log
│   ├── automation.log
│   └── errors.log
├── scripts/
│   ├── setup.py
│   ├── deploy.py
│   └── backup.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_models.py
│   ├── test_auth.py
│   ├── test_orders.py
│   └── test_automation.py
└── docs/
    ├── api.md
    ├── deployment.md
    └── automation.md
```