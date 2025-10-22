# 本地天气查询应用

这是一个简单而美观的本地天气查询应用，用户只需点击一个按钮，授权位置访问后即可查看当地的实时天气信息。您可以将此应用部署到网上，让其他人也能访问和使用。

## 功能特点

- 📍 **一键获取位置**：使用浏览器的地理定位API快速获取用户当前位置
- 🌤️ **实时天气显示**：展示当前温度、天气状况、湿度、风速等关键信息
- 🌅 **日出日落时间**：显示当天的日出和日落时间
- 🎨 **响应式设计**：适配各种屏幕尺寸，从手机到桌面设备
- ✨ **优雅的UI**：采用现代化设计风格，包含平滑动画和过渡效果
- 🌙 **暗黑模式支持**：可切换明暗主题
- 🌐 **轻松部署**：可以部署到多种静态网站托管服务上，让全世界都能访问

## 技术栈

- HTML5
- Tailwind CSS v3 - 用于快速构建现代UI
- Font Awesome - 提供丰富的图标
- 原生JavaScript - 处理位置获取和天气数据逻辑

## 使用说明

1. 打开 `weather-app.html` 文件
2. 点击「获取我的位置和天气」按钮
3. 在浏览器弹出的权限请求中选择「允许」
4. 等待片刻，即可看到您当前位置的天气信息

## 注意事项

- 本应用目前使用模拟天气数据进行展示。如果您想连接真实的天气API：
  1. 前往 [OpenWeatherMap](https://openweathermap.org/) 注册账号并获取API密钥
  2. 将获取的API密钥替换到代码中的 `API_KEY` 变量
  3. 取消注释API调用相关代码，注释掉模拟数据部分

- 请确保您的设备已开启定位服务，并且浏览器有权限访问您的位置信息

- 在某些网络环境下，位置获取可能需要一些时间，请耐心等待

## 本地开发

直接在浏览器中打开 `weather-app.html` 文件即可运行应用，无需额外的构建或服务器环境。

## 部署指南：让其他人也能访问您的网站

要让其他人能够访问您的天气应用，您需要将其部署到一个公共的网络服务器上。以下是几种简单的方法：

### 方法1：使用GitHub Pages（推荐）- 详细图文指南

按照以下步骤，您可以完全通过浏览器操作将网站部署到GitHub Pages：

1. **创建GitHub账号**：
   - 访问 [GitHub.com](https://github.com)
   - 点击右上角的「Sign up」按钮
   - 按照提示完成注册流程

2. **创建新仓库**：
   - 登录后，点击右上角的「+」图标，选择「New repository」
   - 在「Repository name」输入框中输入仓库名称，例如：`weather-app`
   - 确保「Public」选项被选中（免费计划只能创建公开仓库）
   - 其他选项保持默认，点击底部的「Create repository」按钮

3. **手动上传文件**（无需使用命令行）：
   - 在新创建的仓库页面，您会看到「Quick setup」部分
   - 点击「Upload an existing file」链接
   - 您将看到一个文件拖放区域
   - 找到您的项目文件夹（包含`weather-app.html`、`README.md`和`.gitignore`文件）
   - 选择这三个文件并拖拽到上传区域，或者点击「choose your files」浏览并选择文件
   - 文件上传后，在页面底部的「Commit changes」部分添加一条简短的描述，如「部署天气应用」
   - 点击「Commit changes」按钮完成上传

4. **启用GitHub Pages**：
   - 上传完成后，点击仓库顶部的「Settings」选项卡
   - 在左侧边栏中找到并点击「Pages」选项
   - 在「Build and deployment」部分的「Source」下拉菜单中，选择「Deploy from a branch」
   - 然后在下面的「Branch」下拉菜单中选择「main」分支（如果没有main则选择master）
   - 确保目录选择为「/(root)」
   - 点击「Save」按钮
   - GitHub Pages会开始构建您的网站
   - 几分钟后，页面会刷新，您将看到一个绿色的成功消息，以及您网站的URL地址

5. **分享您的网站**：
   - 复制GitHub提供的URL地址
   - 通过电子邮件、社交媒体或其他任何方式分享给他人
   - 任何人访问这个URL都能使用您的天气应用了

6. **更新网站**（如需修改）：
   - 如果您对网站进行了修改，只需再次上传更新后的文件
   - GitHub Pages会自动重新构建网站，几分钟后更新将生效

### 方法2：使用Netlify

1. **注册Netlify账号**：访问 [Netlify.com](https://www.netlify.com) 注册账号

2. **创建新站点**：
   - 登录后，点击「New site from Git」
   - 连接您的GitHub账号并选择您的weather-app仓库
   - 保持默认设置，点击「Deploy site」
   - 部署完成后，Netlify会提供一个随机生成的URL

### 方法3：使用Vercel

1. **注册Vercel账号**：访问 [Vercel.com](https://vercel.com) 注册账号

2. **导入项目**：
   - 登录后，点击「New Project」
   - 导入您的GitHub仓库
   - 点击「Deploy」
   - 部署成功后，Vercel会提供一个域名供访问

### 方法4：使用临时本地服务器（仅限局域网内）

如果您只是想在局域网内（如家庭或办公室）分享这个网站：

1. **使用Python**（如果已安装）：
   - 打开命令提示符或终端
   - 导航到包含 `weather-app.html` 的文件夹
   - 运行命令：`python -m http.server 8000`
   - 在浏览器中访问 `http://您的IP地址:8000` 或 `http://localhost:8000`

2. **使用Node.js**（如果已安装http-server包）：
   - 安装http-server：`npm install -g http-server`
   - 在项目文件夹中运行：`http-server -p 8000`
   - 在浏览器中访问 `http://您的IP地址:8000` 或 `http://localhost:8000`

## 许可证

本项目仅供学习和参考使用。