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
- **AI Skill**：可作为 OpenClaw / Claude Code 的 Agent Skill 使用

## 快速开始

```bash
python emperor_year_converter.py 贞观 2        # 贞观二年 → 公元628年
python emperor_year_converter.py --ad 1644     # 公元1644年 → 崇祯17年 / 顺治1年
python emperor_year_converter.py --search 乾隆  # 搜索年号
python emperor_year_converter.py               # 进入交互模式
```

## CLI 参数

```
用法: python emperor_year_converter.py [选项] [年号] [年数]
```

| 参数 | 说明 | 示例 |
|------|------|------|
| `<年号>` | 查询年号元年对应的公元年 | `python ... 康熙` |
| `<年号> <N>` | 查询年号第N年对应的公元年 | `python ... 贞观 2` |
| `--ad <年份>` | 公元年转帝王纪年（负数为公元前） | `python ... --ad 645` / `--ad -221` |
| `--search <关键词>` | 搜索年号、帝王或朝代 | `python ... --search 乾隆` |
| `--list <朝代>` | 列出某朝代所有年号 | `python ... --list 唐` |
| `--batch <输入文件> [输出文件]` | 从文件批量转换 | `python ... --batch input.txt result.txt` |
| `-h` / `--help` | 显示帮助信息 | |
| *(无参数)* | 进入交互模式 | `python ...` |

### 用法示例

```bash
# 年号 → 公元
python emperor_year_converter.py 贞观 2        # 贞观二年 → 公元628年
python emperor_year_converter.py 康熙 61       # 康熙六十一年 → 公元1722年
python emperor_year_converter.py 洪武           # 洪武元年 → 公元1368年

# 公元 → 年号
python emperor_year_converter.py --ad 645      # 公元645年 → 贞观19年
python emperor_year_converter.py --ad -221     # 公元前221年 → 始皇在位第26年
python emperor_year_converter.py --ad 1644     # 崇祯17年 / 顺治1年

# 搜索
python emperor_year_converter.py --search 乾隆  # 搜索含"乾隆"的年号
python emperor_year_converter.py --search 光武帝 # 搜索帝王名

# 列出朝代
python emperor_year_converter.py --list 唐      # 唐朝所有年号
python emperor_year_converter.py --list 明      # 明朝所有年号

# 批量转换
python emperor_year_converter.py --batch input.txt              # 输出到终端
python emperor_year_converter.py --batch input.txt result.txt   # 保存到文件
```

## 交互模式

无参数运行进入交互模式，支持以下命令：

| 命令格式 | 说明 | 示例 |
|----------|------|------|
| `<年号> [N]` | 年号→公元（N 默认为 1） | `贞观 2`、`康熙` |
| `公元 <N>` / `ad <N>` | 公元→年号 | `公元 645`、`ad 1644` |
| `公元前 <N>` / `bce <N>` | 公元前→年号 | `公元前 221`、`bce 221` |
| `搜索 <词>` / `search <词>` | 搜索年号/帝王/朝代 | `搜索 乾隆`、`search 贞观` |
| `朝代 <词>` / `list <词>` | 列出某朝代所有年号 | `朝代 唐`、`list 明` |
| `批量 <文件> [输出]` / `batch <文件> [输出]` | 从文件批量转换 | `batch input.txt` |
| `q` / `quit` / `exit` / `退出` | 退出 | |

交互示例：

```
═══════════════════════════════════════════
   帝王纪年 ↔ 公元纪年 转换工具
═══════════════════════════════════════════

  > 贞观 2
  ✅ 唐 唐 · 太宗 · 貞觀 2年 → 公元628年
     年号跨度: 公元627年~公元649年（共23年）

  > ad 1644
  📅 公元1644年 对应：
     明(含南明) 明 · 思宗 · 崇禎 17年
     清(含後金) 清 · 世祖 · 順治 1年

  > search 乾隆
  找到 1 条相关记录：
  【清(含後金) 清】
    高宗 · 乾隆  公元1736年~公元1795年（60年）
```

## 批量转换

创建文本文件，每行一条，支持混合格式，`#` 开头为注释：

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
贞观 2      →  唐 太宗 貞觀 2年 = 公元628年 / 西夏 崇宗 貞觀 2年 = 公元1102年
康熙 61     →  清 聖祖 康熙 61年 = 公元1722年
公元 1644   →  明 思宗 崇禎 17年 / 清 世祖 順治 1年
公元前 221  →  秦 始皇(含秦王) 在位第26年

# 统计: 成功 4 条，失败 0 条，共 4 条
```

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
