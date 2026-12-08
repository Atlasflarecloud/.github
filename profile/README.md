# Atlasflarecloud

## 仓库命名规范

组织内的新建业务与工具仓库使用 `${group}_${category}_${name}`。前两段分别表示所属分组和类别，剩余部分是项目名。项目名可以包含下划线，例如 `example_project`。

| 字段 | 含义 | 示例 |
| --- | --- | --- |
| `group` | 仓库所属分组 | `products`（产品）、`tools`（工具） |
| `category` | 分组内的类别 | `game`（游戏）、`agents`（Agent 相关） |
| `name` | 具体项目名 | `example_project` |

命名示例：`products_game_example_project`、`tools_agents_example_project`。

创建仓库时，可将 GitHub 自定义属性 `group` 和 `category` 设置为仓库名的前两段，便于在组织仓库列表中筛选。

本页由 GitHub 约定的 `.github` 仓库提供。
