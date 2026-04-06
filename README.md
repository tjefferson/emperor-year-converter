# 帝王纪年 ↔ 公元纪年 转换工具

中国历代帝王纪年与公元纪年双向转换，覆盖西周厉王（公元前878年）至清宣统（1911年），共 790 条年号记录。

## 特性

- **双向转换**：年号→公元、公元→年号
- **批量转换**：从文件批量读取，支持混合格式，可输出到文件
- **简繁兼容**：输入"贞观"或"貞觀"均可匹配
- **智能匹配**：优先精确匹配年号，无结果时再模糊搜索，避免结果泛滥
- **同名年号**：自动列出所有同名年号（如贞观同时匹配唐、西夏）
- **改朝换代**：公元1644年同时返回崇祯17年和顺治1年
- **输入容错**：自动清理退格键、控制字符等异常输入
- **零依赖**：仅需 Python 3，无第三方库
- **交互模式**：无参数运行进入持续对话，支持 readline 行编辑

## 快速开始

```bash
# 年号 → 公元
python emperor_year_converter.py 贞观 2        # 贞观二年 → 公元628年
python emperor_year_converter.py 康熙 61       # 康熙六十一年 → 公元1722年
python emperor_year_converter.py 洪武           # 洪武元年 → 公元1368年

# 公元 → 年号
python emperor_year_converter.py --ad 645      # 公元645年 → 贞观19年
python emperor_year_converter.py --ad -221     # 公元前221年 → 始皇在位第26年
python emperor_year_converter.py --ad 1644     # 崇祯17年 / 顺治1年

# 搜索年号
python emperor_year_converter.py --search 乾隆

# 列出朝代所有年号
python emperor_year_converter.py --list 唐
python emperor_year_converter.py --list 明

# 批量转换
python emperor_year_converter.py --batch input.txt              # 输出到终端
python emperor_year_converter.py --batch input.txt result.txt   # 保存到文件

# 交互模式
python emperor_year_converter.py
```

## 批量转换

创建一个文本文件，每行一条，支持混合格式，`#` 开头为注释：

```text
# 年号转公元
贞观 2
康熙 61
万历 48
# 公元转年号
公元 645
公元前 221
# 纯数字（正=公元，负=公元前）
1644
-221
```

运行：

```bash
python emperor_year_converter.py --batch input.txt result.txt
```

输出示例：

```
贞观 2      →  唐 唐 太宗 貞觀 2年 = 公元628年 / 西夏 西夏 崇宗 貞觀 2年 = 公元1102年
康熙 61     →  清(含後金) 清 聖祖 康熙 61年 = 公元1722年
公元 1644   →  明(含南明) 明 思宗 崇禎 17年 / 清(含後金) 清 世祖 順治 1年
公元前 221  →  秦 秦 始皇(含秦王) 在位第26年

# 统计: 成功 4 条，失败 0 条，共 4 条
```

## 交互模式命令

| 命令 | 说明 | 示例 |
|------|------|------|
| `年号 [年数]` | 年号→公元 | `贞观 2` |
| `公元 数字` | 公元→年号 | `公元 645` |
| `公元前 数字` | 公元前→年号 | `公元前 221` |
| `搜索 关键词` | 搜索年号 | `搜索 乾隆` |
| `朝代 关键词` | 列出朝代年号 | `朝代 唐` |
| `批量 文件路径 [输出路径]` | 批量转换 | `批量 input.txt` |
| `q` / `退出` | 退出 | |

## 数据来源

年号数据提取自 [书同文汉字网](https://hanzi.unihan.com.cn/Emperor)，共 790 条记录，覆盖：

- 周（西周、东周春秋、东周战国）
- 秦
- 汉（西汉、新、东汉）
- 三国（魏、蜀、吴）
- 晋（西晋、东晋）
- 南北朝（宋、齐、梁、陈、北魏、东魏、西魏、北齐、北周）
- 隋、唐
- 五代十国
- 宋（北宋、南宋）
- 辽、金、西夏
- 元（含蒙古）
- 明（含南明）
- 清（含后金）

## 文件说明

| 文件 | 说明 |
|------|------|
| `emperor_year_converter.py` | 命令行转换工具 |
| `emperor_years_data.json` | 790 条年号数据（JSON 格式） |
| `SKILL.md` | AI Agent Skill 定义（OpenClaw / Claude Code 可用） |

## 要求

- Python 3.6+
