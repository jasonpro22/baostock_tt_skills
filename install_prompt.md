# BaoStock_tt 安装指引

## 严格约束
1. 除非明确要求，否则不修改应用源码
2. 不修改 OpenClaw 配置文件
3. 所有高风险写操作保持关闭
4. 不假设默认路径/名称，以实际探测结果为准
5. 不伪造、生成任何 API key、token、凭证

---

## 环境检查

### 1. 检查 OpenClaw Gateway 状态
```bash
openclaw status
```

### 2. 检查 Python 环境
```bash
python3 --version
pip --version
```

---

## 安装步骤

### 步骤 1: 安装依赖
```bash
pip install baostock pandas numpy --break-system-packages
```

### 步骤 2: 验证 baostock 安装
```bash
python3 -c "import baostock as bs; lg=bs.login(); print('登录:', lg.error_code); bs.logout()"
```

### 步骤 3: 技能文件位置
将以下文件放入 OpenClaw workspace 的 skills 目录：

```
skills/baostock/
├── SKILL.md              # 技能定义
├── install_prompt.md     # 本安装指引
└── scripts/
    ├── MyTT.py           # 技术指标库
    └── technical_analysis.py  # 技术分析脚本
```

### 步骤 4: 测试技术分析
```bash
python3 skills/baostock/scripts/technical_analysis.py sh.600000
```

---

## 验证安装

| 验证项 | 命令 | 预期结果 |
|--------|------|----------|
| baostock 登录 | `python3 -c "import baostock as bs; print(bs.login().error_code)"` | 0 |
| 技术分析 | `python3 skills/baostock/scripts/technical_analysis.py sh.600000` | 输出报告 |

---

## 交付可启动结果

| 服务/组件 | 状态 |
|-----------|------|
| baostock 依赖 | ✅ 已安装 |
| 技能目录 | ✅ skills/baostock/ |
| 技术分析脚本 | ✅ 已验证 |

---

## 使用示例

### 获取股票K线
```python
import baostock as bs
import pandas as pd

lg = bs.login()
rs = bs.query_history_k_data_plus("sh.600000", "date,close", start_date='2025-01-01', end_date='2025-03-01')
data = []
while rs.next():
    data.append(rs.get_row_data())
print(data)
bs.logout()
```

### 技术分析
```bash
python3 skills/baostock/scripts/technical_analysis.py sh.600000
```

---

## 技能触发关键词
- "获取股票历史K线"
- "查询财务数据基本面"
- "分析xxx的技术面"
- "获取宏观经济数据"

---

## 注意事项
1. BaoStock 免费无需注册
2. 数据范围：1990年至今
3. 频率限制：请勿频繁请求
