# 3D数字员工形象系统设计（V1）

> 日期：2026-02-15  
> 对应原型：`/Users/lianjia/88workspace/75DEP/web_ui_3d_employee_avatar_lab_v1.html`

## 1. 目标

- 数字员工从 2D 卡片升级为 3D 拟人角色。
- 每个员工支持独立换装，不互相覆盖。
- 角色状态与业务状态同步（待命/工作中/忙碌）。
- 为后续“服装商城、企业制服、稀有皮肤”预留结构。

## 2. 角色模型策略

### 2.1 分层模型

- Base Body（基础身体）
- Outfit Slots（可替换槽位）
  - Hair
  - Head Gear
  - Torso Outfit
  - Leg Outfit
  - Accessory（眼镜、耳机、工牌）

### 2.2 渲染建议

- 前期：Three.js + 程序化几何（当前原型）
- 中期：GLB 模型 + 骨骼动画（Mixamo/Blender）
- 长期：R3F + 资产流式加载 + LOD

## 3. 数据模型（建议）

### 3.1 employee_appearance

- `id`
- `tenant_id`
- `employee_id`
- `theme` (`formal|casual|cyber|...`)
- `hair_slot`
- `gear_slot`
- `torso_slot`
- `legs_slot`
- `primary_color`
- `secondary_color`
- `updated_at`

唯一索引：`tenant_id + employee_id`

### 3.2 wardrobe_item

- `id`
- `tenant_id`（平台公共素材可为空）
- `slot_type`
- `rarity`
- `asset_url`
- `material_meta` (json)
- `unlock_rule`
- `is_deleted`

## 4. 接口建议

- `GET /api/v1/employees/:id/appearance`
- `PUT /api/v1/employees/:id/appearance`
- `GET /api/v1/wardrobe/items?slot=hair`
- `POST /api/v1/employees/:id/appearance/presets`
- `GET /api/v1/employees/:id/state`

## 5. 状态联动规则

- `idle`：角色待机动画 + 冷色状态灯
- `working`：执行动作动画 + 中强度屏幕辉光
- `busy`：高频动作动画 + 暖色告警辉光

## 6. 资产与性能约束

- 单角色 GLB 目标：`<= 4MB`
- 单套服装部件：`<= 800KB`
- 移动端首屏：`<= 2 个角色同时渲染`
- 低端设备自动降级：
  - 关闭阴影
  - 降低抗锯齿
  - 关闭复杂后处理

## 7. 安全与合规

- 租户隔离：角色造型仅在本租户可见
- 审计记录：造型变更写入审计日志
- 版权治理：所有素材必须可追踪来源与授权

## 8. 里程碑建议

- Phase 1（1-2周）：程序化 3D 原型 + 独立换装数据结构
- Phase 2（2-4周）：接入 GLB 角色与服装槽位
- Phase 3（4-6周）：服装资产管理后台 + 预设模板
- Phase 4（6-8周）：商城化与稀有度体系
