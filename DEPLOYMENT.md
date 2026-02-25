# GitHub Pages 部署指南

参考「视频对比」项目的部署方式，将即梦 Seedance 前端部署到 GitHub Pages。

## 前置准备

1. 确保你有 GitHub 账号
2. 本项目当前未初始化 Git，需先初始化并关联远程仓库

## 部署步骤

### 1. 在 GitHub 上创建仓库

1. 登录 GitHub
2. 点击右上角 "+" → "New repository"
3. 填写仓库名称（例如：`seedance-web` 或 `jimeng-seedance`）
4. 选择 **Public**（GitHub Pages 免费版需公开仓库）
5. **不要**勾选 "Initialize this repository with a README"
6. 点击 "Create repository"

### 2. 本地初始化并推送代码

在「即梦seedance前端网页」项目目录下执行：

```bash
# 进入项目目录
cd "/Users/lucien.xu/Desktop/📁代码/代码汇总/即梦seedance前端网页"

# 初始化 Git（当前目录尚未是 git 仓库）
git init

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: 即梦 Seedance 前端"

# 添加远程仓库（本项目：xuyang673-cpu/seedance-web）
git remote add origin https://github.com/xuyang673-cpu/seedance-web.git

# 使用 main 分支并推送
git branch -M main
git push -u origin main
```

### 3. 启用 GitHub Pages（Source: GitHub Actions）

1. 打开该仓库页面
2. 点击 **Settings**（设置）
3. 左侧菜单找到 **Pages**
4. 在 **Build and deployment** 的 **Source** 中：
   - 选择 **GitHub Actions**
5. 无需其他操作，保存即可

### 4. 触发部署与验证

- 完成第 2 步推送后，GitHub Actions 会自动运行「Deploy to GitHub Pages」工作流
- 在仓库顶部点击 **Actions** 可查看运行状态
- 部署成功后，访问地址为：
  ```
  https://xuyang673-cpu.github.io/seedance-web/
  ```

## 后续更新部署

每次推送到 `main` 分支都会自动重新部署：

```bash
git add .
git commit -m "更新说明"
git push origin main
```

## 常见问题

- **404 或打不开**：确认仓库为 Public，并等待 1～2 分钟再刷新
- **部署失败**：在仓库 **Settings → Pages** 确认 Source 为 **GitHub Actions**；在 **Actions** 里查看具体报错日志
- **`HttpError: Resource not accessible by integration`**：
  1. 打开仓库 **Settings → Actions → General**
  2. 找到 **Workflow permissions**
  3. 选择 **Read and write permissions**（不要选 “Read repository contents and packages only”）
  4. 点击 **Save**
  5. 到 **Actions** 里重新运行失败的 workflow（Re-run all jobs），或再推一次代码触发部署
- **路径问题**：当前站点入口为根目录的 `index.html`，无需子路径

## 参考

- 部署流程与「视频对比」项目一致，使用同一套 GitHub Actions 配置（`.github/workflows/deploy.yml`）
