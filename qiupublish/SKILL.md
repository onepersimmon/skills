---
name: qiupublish
description: Use when user types qiupublish -b or qiupublish -f. Handles backend microservice publishing (NuGet/local reference detection, EF migration check, Docker image build) and frontend publishing (README image spec extraction, build, Docker push).
---

# qiupublish — 秋创发布工作流

## 触发条件
- 用户输入 `qiupublish -b` → 执行**后端发布流程**
- 用户输入 `qiupublish -f` → 执行**前端发布流程**

---

## 一、后端发布流程（`-b`）

按以下步骤**严格顺序**执行，每步完成后向用户简报结果。

### 步骤 1：识别当前修改的微服务

1. 确认用户当前所在的工作区或最近修改的文件。
2. 判断修改的是哪个微服务模块（如 `Burn.Abp.AssetManagement`）。
3. **向用户确认**：「检测到你正在修改 XXX 微服务，是否正确？」

### 步骤 2：检查宿主项目引用方式

1. 找到宿主项目 `Burn.Abp.HuiRong.Microservice` 中对应的 Host csproj 文件。
   - 路径模式：`microservices/Burn.Abp.HuiRong.<ModuleName>.Host/Burn.Abp.HuiRong.<ModuleName>.Host.csproj`
2. 读取 csproj 内容，查找对该微服务模块的引用：
   - `<ProjectReference Include="...">` → **本地路径引用**
   - `<PackageReference Include="Burn.Abp.<ModuleName>.*" Version="...">` → **NuGet 引用**
3. 向用户报告引用方式。

### 步骤 3A：本地路径引用分支

直接跳转到**步骤 5（共同尾部）**。

### 步骤 3B：NuGet 引用分支

按以下子步骤执行：

#### 3B-1. 递增版本号
1. 找到微服务模块根目录的 `common.props` 文件。
2. 读取当前 `<Version>` 值（如 `1.1.4`）。
3. 递增末位版本号（如 `1.1.4` → `1.1.5`），或若为 alpha 版则递增后缀（如 `alpha20260307.5` → `.6`）。
4. 更新 `common.props` 中的版本号。

#### 3B-2. 打包并推送 NuGet
1. 进入微服务模块的 `nupkg/` 目录。
2. 参考 `common.ps1` 中的项目列表，对每个项目执行打包：
   ```bash
   # 在模块根目录执行
   dotnet pack -c Release -o ./nupkgs
   ```
3. 推送到私有 NuGet 源：
   ```bash
   # 遍历推送所有 nupkg
   for pkg in nupkgs/*.nupkg; do
       dotnet nuget push "$pkg" -k 12345trewq -s http://nuget.i7mi.com/v3/index.json --skip-duplicate
   done
   ```

#### 3B-3. 更新宿主项目引用版本
1. 在宿主项目的 Host csproj 中，将所有 `Burn.Abp.<ModuleName>.*` 的 `PackageReference` 版本更新为新版本号。
2. 执行 `dotnet restore --force` 确保拉取到最新包。

完成后继续**步骤 5（共同尾部）**。

### 步骤 5：共同尾部 — 迁移检查 + Docker 构建

#### 5-1. 检查是否需要 EF 迁移
1. 进入宿主项目 Host 目录（如 `microservices/Burn.Abp.HuiRong.AssetManagement.Host/`）。
2. 查看 `Migrations/` 目录下最新的迁移文件时间戳。
3. 检查微服务模块中是否有 Entity 或 DbContext 的变更（新增字段、新增实体等）。
4. **如果需要迁移**：
   ```bash
   cd <宿主项目Host目录>
   dotnet ef migrations add <MigrationName> --project .
   ```
   向用户确认迁移文件内容是否正确。
5. **如果不需要迁移**：向用户报告无需迁移，继续。

#### 5-2. 修改 build-all-images.sh
1. 打开 `etc/mac/build-all-images.sh`。
2. 将**所有服务行注释掉**（加 `#` 前缀）。
3. 将**本次修改的微服务对应行取消注释**（去掉 `#`）。
4. 向用户展示修改后的文件内容进行确认。

#### 5-3. 执行构建
```bash
cd <Burn.Abp.HuiRong.Microservice>/etc/mac
chmod +x build-all-images.sh build-image.sh
./build-all-images.sh
```

等待构建完成，向用户报告结果。

---

## 二、前端发布流程（`-f`）

### 步骤 1：检查 README 镜像规范

1. 读取当前前端项目根目录的 `README.md`。
2. 查找以下信息：
   - `docker build` 命令（提取镜像名和 tag）
   - `docker push` 命令
   - `docker login` 命令（如有）
3. 提取出：
   - **镜像全名**（如 `crpi-0kxun921ghao17rn.cn-shenzhen.personal.cr.aliyuncs.com/nokecy/huirong_web:dev`）
   - **平台要求**（通常为 `linux/amd64`）
4. 向用户报告提取到的镜像规范。

### 步骤 2：构建前端项目

根据项目类型选择构建命令：

| 项目 | 构建命令 |
|------|---------|
| huirong_react（React/Umi） | `npm run build` |
| huirong_uni（UniApp H5） | `pnpm build:h5` |

执行构建并等待完成。

### 步骤 3：构建并推送 Docker 镜像

1. **构建镜像**（必须指定 `--platform linux/amd64`）：
   ```bash
   docker build --platform linux/amd64 -t <从README提取的镜像名> .
   ```
2. **推送镜像**：
   ```bash
   docker push <镜像名>
   ```
   - 如果推送失败提示未登录，先执行 README 中的 `docker login` 命令。

向用户报告发布完成。

---

## 已知项目映射表

### 后端微服务

| 微服务模块 | 宿主 Host 目录 | build-all 中的镜像名 |
|-----------|--------------|---------------------|
| AssetManagement | `microservices/Burn.Abp.HuiRong.AssetManagement.Host` | `huirong_assetmanagementservice` |
| System | `microservices/Burn.Abp.HuiRong.System.Host` | `huirong_systemservice` |
| Workflow | `microservices/Burn.Abp.HuiRong.Workflow.Host` | `huirong_workflowservice` |
| AuthServer | `applications/Burn.Abp.HuiRong.AuthServer.Host` | `huirong_authservice` |
| Gateway | `gateways/Burn.Abp.HuiRong.AdminAppGateway.Host` | `huirong_webpublicgateway` |

### 前端项目

| 项目 | 包管理器 | 构建命令 | 镜像名 |
|------|---------|---------|--------|
| huirong_react | npm | `npm run build` | `crpi-0kxun921ghao17rn.cn-shenzhen.personal.cr.aliyuncs.com/nokecy/huirong_web:dev` |
| huirong_uni | pnpm | `pnpm build:h5` | `crpi-0kxun921ghao17rn.cn-shenzhen.personal.cr.aliyuncs.com/nokecy/huirong_h5:dev` |

### 关键基础设施

| 项目 | 说明 |
|------|------|
| NuGet 私有源 | `http://nuget.i7mi.com/v3/index.json`，API Key: `12345trewq` |
| Docker 仓库 | `crpi-0kxun921ghao17rn.cn-shenzhen.personal.cr.aliyuncs.com`，用户名: `nokecy@163.com` |
| 构建脚本目录 | `Burn.Abp.HuiRong.Microservice/etc/mac/` |
| 宿主项目 | `Burn.Abp.HuiRong.Microservice`（路径: `/Users/persimmon/project/huirong/Burn.Abp.HuiRong.Microservice`） |
