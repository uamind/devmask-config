# DevMask 机型模板库

在线模板库的数据源：DevMask WebUI 从本仓读取机型模板，用户可在设备端预览并套用。

## 目录

```
templates/<category>/<brand>/<name>.toml   # 单个机型模板
dist/templates.toml                        # 聚合文件，WebUI 一次拉全量用
.github/scripts/bundle_templates.py        # 由 templates/ 重新生成聚合文件
.github/scripts/validate_templates.py      # 字段校验
```

分类：`common`（通用）、`gaming`（游戏）、`transcend`（破限）。

## 来源与许可

- 初始快照来自 Device Faker 社区模板仓 [Seyud/device_faker_config](https://github.com/Seyud/device_faker_config)，按 **MIT** 许可引入，见 [LICENSE-MIT](LICENSE-MIT)。
- 模板内容版权归各自贡献者；本仓由 DevMask 团队维护，提交即同意以 MIT 发布。
- DevMask 主仓：[uamind/DevMask](https://github.com/uamind/DevMask)。

## 贡献

1. 在 `templates/<category>/<brand>/` 下新增或修改 `<name>.toml`（`[templates."<name>"]` 单表）。
2. 至少提供 `model`（或 `marketname`）与 `fingerprint`；字段含义见主仓 [CONFIG.md](https://github.com/uamind/DevMask/blob/main/docs/CONFIG.md)。
3. 重新生成聚合文件并一起提交：

```bash
python .github/scripts/bundle_templates.py
python .github/scripts/validate_templates.py
```

4. 提 PR，说明机型来源（公开参数页 / 真机 dump）。

## 更新节奏

聚合文件 `dist/templates.toml` 必须与 `templates/` 同步；WebUI 以它的 blob sha 作为缓存版本号，缺更新会导致客户端拿到旧列表。
