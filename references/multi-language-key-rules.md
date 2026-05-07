# Multi-language Key Rules

目标：让新的多语言 key 规整统一，便于识别、复用、追溯和避免重复。

## Project Prefix

| 项目 | 项目名 |
|---|---|
| Dailyyoga | `dy` |
| Dancefitme | `dfm` |
| MuscleMonster | `mm` |

默认技术格式：

| 项目 | 默认格式 |
|---|---|
| `mm` | Flutter |
| `dy` | 非 Flutter |
| `dfm` | 非 Flutter |

如果需求评审后明确某项目采用 Flutter 技术，后置修改为 Flutter 格式。

## Naming Formats

### Flutter 项目

格式：

```text
【项目名模块页面名文案位置名称】
```

规则：

- 不包含空格。
- 不包含下划线。
- 不包含其他符号。
- 需要包含大写，推荐从模块名开始使用首字母大写拼接。
- 项目名前缀保持小写，例如 `mm`。

示例：

```text
mmHomeEbookNewbookTip
```

### 非 Flutter 项目

格式：

```text
【项目名_模块名页面名_文案位置名称】
```

规则：

- 不包含大写。
- 不包含空格。
- 除下划线 `_` 外，不包含其他符号。
- 项目名、模块页面名、文案位置名称之间用下划线连接。

示例：

```text
dy_home_ebook_newbook_tip
```

## Name Parts

### 1 项目名

使用 `dy`、`dfm`、`mm` 三选一。

### 2 模块名页面名

逐级定义文案应用场景，建议至少 2 个及以上层级，目的是清晰定位。

优先策略：

1. 对已有产品模块或页面，先查询历史 key 的命名格式和用词。
2. 尽量保证与多数历史 key 的格式和用词一致。
3. 推荐使用当前产品中已有的名词，例如：
   - `ob`
   - `smartcoach`
   - `practice`
   - `home`
   - `challenge`
   - `community`

### 3 文案位置名称

明确文案所在的精确位置。

推荐词：

| 场景 | 推荐词 |
|---|---|
| 标题 | `title` |
| 副标题 | `subtitle` |
| 问题 | `question` |
| 答案 | `answer` |
| 按钮 | `btn` |
| 提示 | `tip` |
| 开关 | `switch` |

可以辅助使用数字：

- 少量枚举可用 `answer1`、`answer2`。
- 如果很可能超过 10 个，使用 `answer01`、`answer02`。

## Do Not Put Copy Text Into Keys

不要把文案原文放进 key。

示例：

| 不推荐 | 推荐 | 原因 |
|---|---|---|
| `chooseyourtargetpart` | `bodypart` | key 应描述业务位置或含义，不应直接塞入文案 |
| `startyour7dayplanbtn` | `plan_start_btn` | 文案变化会导致 key 不稳定 |

## Reuse Rules

通用文案优先找双端已有 key 复用。

常见通用文案包括：

- continue
- cancel
- save
- done
- next
- ok
- yes
- no
- retry
- confirm

复用前必须检查：

1. 英文表意是否符合当前场景。
2. 繁中表意是否符合当前场景。
3. 大小写是否符合当前 UI 预期。
4. 双端是否都已有且含义一致。

如果无法查询历史 key，输出时标注：

```text
该文案较通用，建议先查询双端已有 key 后再新增。
```

## Stability Rules

- key 避免频繁改动。
- 避免重复。
- 除非明确需求，慎重修改已有 key 的文案。
- 修改已有 key 文案前，必须联系双端开发确认应用场景，避免影响其他位置文案。

## Generation Process

生成 key 时按以下步骤：

1. 确认项目：`dy` / `dfm` / `mm`。
2. 判断技术格式：Flutter / 非 Flutter。
3. 拆解模块页面路径，至少使用 2 个层级。
4. 选择文案位置名称，例如 `title`、`subtitle`、`btn`、`tip`。
5. 判断是否为通用文案，若是则优先建议复用。
6. 检查是否把文案原文塞入 key，如有则改为业务语义。
7. 输出最终 key 和命名拆解。

## Output Template

```markdown
推荐 key：`待生成`

格式：Flutter / 非 Flutter

命名拆解：
- 项目名：`dy` / `dfm` / `mm`
- 模块页面名：`待补充`
- 文案位置名称：`待补充`

检查结果：
- 是否符合格式：是 / 否
- 是否包含文案原文：否
- 是否建议复用已有 key：是 / 否
- 备注：待补充
```

## Examples

### Example 1: mm Flutter

输入：

```text
项目：mm
页面：首页 ebook 新书提示
文案位置：提示
```

输出：

```text
mmHomeEbookNewbookTip
```

拆解：

- `mm`：MuscleMonster
- `HomeEbookNewbook`：home 模块 / ebook 场景 / newbook 文案语义
- `Tip`：提示文案

### Example 2: dy 非 Flutter

输入：

```text
项目：dy
页面：首页 ebook 新书提示
文案位置：提示
```

输出：

```text
dy_home_ebook_newbook_tip
```

拆解：

- `dy`：Dailyyoga
- `home_ebook_newbook`：home 模块 / ebook 场景 / newbook 文案语义
- `tip`：提示文案

### Example 3: 通用文案

输入：

```text
项目：dfm
文案：Continue
位置：按钮
```

输出要求：

```text
该文案较通用，建议先查询双端已有 key 后再新增。需要至少检查英文、繁中表意和大小写是否符合当前按钮场景。
```

如果用户确认必须新增，再根据页面路径生成具体 key。
