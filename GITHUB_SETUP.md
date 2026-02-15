# GitHub发布步骤

由于没有安装GitHub CLI工具，需要手动创建GitHub仓库。请按照以下步骤操作：

## 1. 创建GitHub仓库

1. 访问：https://github.com/new
2. 仓库名称：`digital-employee-market`
3. 描述：`数字员工市场与雇佣中心 - 游戏化的数字员工管理平台`
4. 可见性：选择 **Public**（公开）或 Private（私有）
5. **不要** 初始化 README、.gitignore 或 LICENSE（我们已经有了）
6. 点击 "Create repository"

## 2. 连接本地仓库到GitHub

创建仓库后，GitHub会显示连接命令。在 `/Users/lianjia/88workspace/75dep` 目录下运行：

```bash
cd /Users/lianjia/88workspace/75dep
git branch -M main
git remote add origin https://github.com/你的用户名/digital-employee-market.git
git push -u origin main
```

## 3. 项目文件说明

- **主要文件**：
  - `web_ui_3d_market_hiring_stage_v3.html` - 最新版本界面（建议直接访问此文件）
  - `README.md` - 项目说明文档

- **设计文档**：
  - `web_ui_design_market_hiring_v1.md` - V1设计文档
  - `web_ui_3d_market_hiring_stage_v2.md` - V2结构调整

- **资源文件**：
  - `assets/kenney_blocky-characters_20/` - 3D角色模型资源

## 4. 快速体验

项目部署后，直接在浏览器中打开 `web_ui_3d_market_hiring_stage_v3.html` 即可体验界面效果。

---

**提示**：如果想要GitHub Pages托管，可以在仓库设置中启用GitHub Pages，选择main分支，然后通过 `https://你的用户名.github.io/digital-employee-market/` 访问。
