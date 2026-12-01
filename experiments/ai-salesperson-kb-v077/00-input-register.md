# AI 业务员知识库实验 · 材料登记表

> 实验：`ai-salesperson-kb-v077`
>
> 状态：资料同步完成，待人工审核
>
> 当前停点：第 2 步设计文档评审中，尚未冻结；不得生成 Demo。

[资料总表与使用规则](../../docs/workflow-materials.md) · [0–7 步工作流](../../docs/prd-to-demo.md) · [设计文档模板](../../docs/design-doc-template.md)

## 1. 工作流与项目输入

| ID | 类型 | 精确来源 | 版本锁 | 角色 | 状态 |
| --- | --- | --- | --- | --- | --- |
| FLOW-01 | 工作流程 | `docs/prd-to-demo.md` | 与本登记表同一 Git 提交 | 流程真源 | 已登记 |
| FLOW-02 | 资料规则 | `docs/workflow-materials.md` | 与本登记表同一 Git 提交 | 资料真源 | 已登记 |
| FLOW-03 | 设计文档模板 | `docs/design-doc-template.md` | 与本登记表同一 Git 提交 | 模板真源 | 已登记 |
| PRD-01 | PRD | `source-prd.md` | SHA-256 `1cda47a0e65d46abdef63cf53fdae234145eb544fced34cd10b105e1fab60307` | 产品真源快照 | 已锁定 |
| FRAME-01 | 实验框架 | `00-framework.md` | v0.3 | 本实验已审核框架 | 已锁定，材料说明已纠偏 |
| EXTRACT-01 | PRD 提取 | `01-prd-extraction.md` | 2026-11-30 审核版 | 第 1 步已审核产物 | 已锁定 |
| DESIGN-01 | 设计文档 | `02-design-document.md` | v0.2 | 第 2 步草案 | 评审中，暂停冻结 |

## 2. GOS 设计系统

统一仓库：`https://github.com/qingping520727/gos-design`

锁定提交：`3d31c614be9a3df4c37ae5e951a7023d9f5aac31`

| ID | 类型 | 仓库路径 | 版本锁 | 角色 | 状态 |
| --- | --- | --- | --- | --- | --- |
| GOS-GOV-01 | 治理 | `00-governance/` | commit `3d31c614...` | 冲突与真源规则 | 已锁定 |
| GOS-FND-01 | 基础规范 | `01-foundations/` | commit `3d31c614...` | 视觉与可访问性真源 | 已锁定 |
| GOS-TOKEN-01 | Token | `tokens/source/gos.tokens.json` | blob `6a3dd30efdde02254305857e33aab8311f19b0e8` | 数值真源 | 已锁定 |
| GOS-CMP-01 | 组件契约 | `02-components/` | tree `648dae8dbb831cc49f942e28847444fa2d01bd99` | 组件行为真源 | 已锁定 |
| GOS-SHELL-01 | App Shell | `03-patterns/app-shell.md` | blob `cddaed8bd7727fef57384bfd76276a8d7b3acef5` | 页面框架模式 | 已锁定 |
| GOS-PATTERN-01 | 页面模式 | `03-patterns/` | commit `3d31c614...` | 列表、表单、详情和状态模式 | 已锁定 |
| GOS-QA-01 | 质量门禁 | `04-quality/` | commit `3d31c614...` | 设计与交付验收 | 已锁定 |

## 3. GOS × Ant 映射

映射位于 GOS 仓库的已批准实现版本中，属于适配层，不是核心规范真源。

表中 `r33` 的完整目录为 `pages/dashboards/operations/versions/1106-ui-20261112-r33-unauthorized-trend/`。

| ID | 内容 | 仓库路径 | 版本锁 | 状态 |
| --- | --- | --- | --- | --- |
| GOS-ANT-01 | 全局/组件主题映射 | `r33/source/organization-tree-select/gos-theme.ts` | blob `d2e3e32780d7f59d628ff0cc1abc61125054332e` | 已锁定 |
| GOS-ANT-02 | 筛选控件映射 | 同目录 `gos-filter-theme.ts` | blob `9ded5b58bf3f0702c37c2859a7aa8e499531076e` | 已锁定；按需使用 |
| GOS-ANT-03 | 依赖基线 | 同目录 `package.json` | blob `fe05c774758eeba56a45638a11403d16036ce456`；`antd ^6.6.6` | 与设计草案 `6.7.2` 存在待确认冲突 |

## 4. GOS 图标

| ID | 类型 | 仓库路径 | 版本锁 | 状态 |
| --- | --- | --- | --- | --- |
| GOS-ICON-01 | 图标规范 | `01-foundations/iconography.md` | blob `8424770fb7bf660ea53fcd43079ab0406e25c25d` | 已锁定 |
| GOS-ICON-02 | 通用 SVG 资产 | `preview/assets/icons/` | tree `0370276e69b4f5107b7f98337beebd297171ee05` | 已定位；逐个核对语义 |
| GOS-ICON-03 | 页面自定义资产清单 | `r33/assets/custom-icons-manifest.json` | blob `c2f7821ed249fc8c05c59c37ebc4373bea9fcbb3` | 页面专用，不当作全局库 |
| LOCAL-EVIDENCE-01 | 编译内嵌 GOS 图标/Token | 仓库根 `index.html` | 与本登记表同一 Git 提交 | 运行证据；非编辑真源 | 已登记 |

## 5. 参考与案例

| ID | 类型 | 来源 | 允许用途 | 状态 |
| --- | --- | --- | --- | --- |
| REF-01 | Refero 视觉参考 | `00-framework.md` 第 4 节记录的样式、屏幕和流程 ID | 解释设计方向，不定义业务规则 | 已登记 |
| CASE-01 | 流程案例 | `demos/knowledge-base/README.md` | 验证模板可落地 | 已登记；非规范性 |
| ANT-DOC-01 | Ant 官方文档 | 设计文档中已登记链接 | 仅补充已锁定映射未覆盖的 API 证据 | 已登记；非产品事实 |

## 6. 盲测对照组

以下材料在第 7 步验收完成前禁止读取内容，只保留路径和指纹。

| ID | 对照物 | 原路径 | SHA-256 | 状态 |
| --- | --- | --- | --- | --- |
| CTRL-01 | 现有交互设计 | `/Users/qingping/Documents/产品原型/AI业务员/PRD/AI业务员交互设计.md` | `339b79145d5e01ed87035809e9eb12af9014ab918f63172062c36a7dd3bb0930` | 禁止提前读取 |
| CTRL-02 | 现有设计文档 | `/Users/qingping/Documents/产品原型/AI业务员/设计文档/设计文档.md` | `339b79145d5e01ed87035809e9eb12af9014ab918f63172062c36a7dd3bb0930` | 禁止提前读取 |
| CTRL-03 | 独立原型入口 | `/Users/qingping/Documents/产品原型/产品原型/知识库/index.html` | `f130e44f89d5a534d5a29485fe85d6c421c0cef9b65bd4b13092fffed6927d2b` | 禁止提前读取 |
| CTRL-04 | 独立原型逻辑 | `/Users/qingping/Documents/产品原型/产品原型/知识库/prototype.js` | `53a9ee4a4147fa880016c662b7137cc2983f484ab44d652b28d149e58f45c95b` | 禁止提前读取 |
| CTRL-05 | 独立原型样式 | `/Users/qingping/Documents/产品原型/产品原型/知识库/styles.css` | `b58cdcf576654d047123adc962d6a62192c22b5892658d19704360991c76a5cc` | 禁止提前读取 |

## 7. 当前停点与未决问题

| 项目 | 记录 | 是否阻断第 2 步冻结 |
| --- | --- | --- |
| GOS 资料 | 已定位并锁定提交，不再按“缺失”处理 | 否 |
| Ant 版本 | 映射基线 `^6.6.6`，设计草案写 `6.7.2` | 是，保留待确认 |
| 图标覆盖 | 规范和资产已定位，知识库所需语义尚未逐项核对 | 是，保留待确认 |
| 平台 Figma 模板 | 尚未提供独立模板 | 否；当前实验框架已人工审核，但后续补充会触发复审 |
| 设计文档同步 | `02-design-document.md` 尚未按新材料重写映射章节 | 是；资料总表审核后再逐项修改 |

本轮不解决以上问题，只保证资料已完整登记并可在其他电脑继续。
