# 发行文件与 GPL 条款

核对已发布的大小与哈希，识别非官方上游修改，并在再分发时包含所需源码和声明。

[返回首页](Home) · [玩家指南](玩家指南) · [服主安装](服主安装)

## 验证文件大小与 SHA-256

| 文件 | 字节 | SHA-256 |
| --- | --- | --- |
| `RealisticVillagers-AI-1.7.3-universal-1.21.7-26.2.jar` | 4956804 | `C4C4A90EF4D5F8CC2041937286821D3198D1AC32B6CCC284D9F1FF6724BC6883` |
| `RealisticVillagers-3.3.6.8-purpur-1.21.7-26.2-zh_CN-original-survival-visibility-compat-v9-home-selection.jar` | 4410866 | `25F99EC3D95CCBB35234A493DB7928C7001048AEA6A24D036ECC9AC982F56744` |

这些标识属于同一已验证发行批次。对应源码随发行包放在 `source/` 目录中。此文档源码不嵌入二进制文件；请从授权发行包获取，并在安装前核对校验清单。

## 按 GPL-3.0-only 再分发

发行包必须包含 GPL 文本、两个发行 JAR 的完整未混淆对应源码、测试、构建/补丁工具和修改说明。不要将源码安装到 `plugins/`。

购买或支持费用可以涵盖预构建成品、验证、模板、文档、更新交付及所述支持，但不会限制接收者的 GPL 权利。

## 注明上游并标记为非官方修改

RealisticVillagers 由 Matsubara 及其贡献者创建。原项目位于[上游 GitHub 仓库](https://github.com/aematsubara/RealisticVillagers)。

此发行版中的 RealisticVillagers 核心是**非官方 GPL 修改版**。上游作者与此发行版无关联，也不认可或支持它。RealisticVillagersAI 是独立附加组件。

公开的上游父 POM 无法简单地用 Maven 逐字节复现最终修改对象。因此，对应源码包包含锁定基线说明和补丁工具。请阅读包根目录的 `README-源码包总说明.md` 和源码树中的 `source/RealisticVillagers/RELEASE-NOTES-GPL.md`。

## 不要捆绑第三方软件

不要再分发可选的商业依赖。提供器模板只包含配置和原创素材，不包含专有插件代码。

从公开软件包中排除历史候选文件和 `.codex-backups`。发布前，请确保两个发行 JAR、对应源码目录、许可证、修改声明、管理员指南、Wiki 和校验清单描述的是同一批次。
