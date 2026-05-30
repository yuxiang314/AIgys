# GitHub Pages 部署指南

## 快速部署步骤

### 方法一：使用 GitHub 网页界面（推荐新手）

1. **创建仓库**
   - 登录 GitHub 账号
   - 点击右上角的 "+" → "New repository"
   - Repository name 输入 `aigys` 或你喜欢的名字
   - 选择 Public
   - 点击 "Create repository"

2. **上传文件**
   - 在仓库页面，点击 "uploading an existing file"
   - 将项目中的所有文件和文件夹拖入上传区域
   - 点击 "Commit changes"

3. **启用 GitHub Pages**
   - 进入仓库的 Settings（设置）
   - 左侧菜单找到 "Pages"
   - Source 下选择 "Deploy from a branch"
   - Branch 选择 "main" 和 "/ (root)"
   - 点击 "Save"

4. **等待部署**
   - 等待 1-2 分钟
   - 你的网站将上线：`https://你的用户名.github.io/仓库名`

### 方法二：使用 Git 命令行

1. **初始化 Git 仓库**
   ```bash
   cd AIgys
   git init
   ```

2. **添加所有文件**
   ```bash
   git add .
   git commit -m "Initial commit - AIgys 建筑供应商查询平台"
   ```

3. **关联远程仓库**
   ```bash
   git remote add origin https://github.com/你的用户名/仓库名.git
   ```

4. **推送代码**
   ```bash
   git branch -M main
   git push -u origin main
   ```

5. **启用 GitHub Pages**（同方法一）

## 验证部署成功

部署完成后，访问以下地址验证：
```
https://你的用户名.github.io/仓库名/
```

你应该能看到网站首页。

## 常见问题

### 1. 页面显示 404 错误
- 检查 GitHub Pages 设置是否正确
- 确认文件是否在仓库根目录
- 等待几分钟后再试（部署需要时间）

### 2. CSS/JS 文件加载失败
- 确保文件路径正确
- 检查文件名大小写（Linux 区分大小写）
- 刷新浏览器缓存：Ctrl + F5

### 3. 图片不显示
- 图片文件应在 `images/` 文件夹
- 检查 HTML 中的图片路径是否正确
- 确认图片文件已上传到仓库

### 4. 数据不保存
- 所有数据存储在浏览器 LocalStorage
- 不同浏览器或设备数据不共享
- 清除浏览器缓存会丢失数据

## 自定义域名（可选）

如果你有自己的域名，可以绑定到 GitHub Pages：

1. 在仓库 Settings → Pages
2. Custom domain 输入你的域名
3. 在你的域名 DNS 设置中添加：
   - CNAME 记录：`www` → `你的用户名.github.io`
   - A 记录：`@` → `185.199.108.153` 等 GitHub IP

## 后续更新

更新代码后，只需：
```bash
git add .
git commit -m "Update"
git push
```

GitHub Pages 会自动重新部署。

## 注意事项

1. GitHub Pages 不支持服务端代码（如 PHP、Node.js）
2. 免费版有带宽限制（约 100GB/月）
3. 公开仓库才能使用 GitHub Pages（免费版）
4. 私有仓库需要 GitHub Pro

## 获取帮助

如果遇到问题：
- 查看 GitHub Pages 官方文档：https://docs.github.com/cn/pages
- 检查仓库的 Actions 标签页看部署日志
- 给我提 Issue 或邮件联系
