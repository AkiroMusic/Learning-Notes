# Python 30-Day Review Handbook（Python 30 天课程复习手册·双语重构版）

> **Use this handbook for quick review, not for passive reading.**  
> 这份手册用于课程刷完后的快速复习，不要当成另一套从头精读的教材。优先看代码、回忆语法、亲手运行练习；不会的点再回看视频。

## 英文授课适应方式 | Getting Used to English Instruction

每天额外花 3–5 分钟：

1. 先读当天的英文 `Core idea`，尝试不看中文复述。
2. 术语优先记英文原词，例如 `mutable`、`iterator`、`exception`、`schema`。
3. 识别英文题干动词：`implement`、`compare`、`trace`、`debug`、`validate`。
4. 遇到英文报错，先看错误类型（error type）和调用堆栈（traceback），不要立刻整段翻译。

### 常见作业指令 | Common Instruction Verbs

| English instruction | 中文含义 | 你需要做什么 |
|---|---|---|
| `Define ...` | 定义…… | 写出概念、变量、函数或类的定义。 |
| `Implement ...` | 实现…… | 写出可运行代码，而不只是描述思路。 |
| `Explain the difference between A and B.` | 解释 A 和 B 的区别 | 比较用途、行为和适用场景。 |
| `Compare ...` | 比较…… | 从指定维度列出相同点与不同点。 |
| `Trace the code.` | 跟踪代码执行 | 按执行顺序记录变量变化和函数调用。 |
| `Predict the output.` | 预测输出 | 不运行代码，先推断结果。 |
| `Debug the program.` | 调试程序 | 找到错误原因并验证修复。 |
| `Refactor the code.` | 重构代码 | 不改变外部行为，改善结构或可读性。 |
| `Validate the input.` | 验证输入 | 检查类型、格式、范围和必填字段。 |
| `Handle the exception.` | 处理异常 | 使用 `try / except` 等机制处理错误。 |
| `Justify your choice.` | 说明选择依据 | 不仅给答案，还解释设计原因。 |
| `Discuss the time complexity.` | 讨论时间复杂度 | 用 `O(n)`、`O(log n)` 分析成本。 |

### 常见 Python 报错词汇 | Common Python Error Vocabulary

| Error / term | 中文理解 | 常见原因或排查方向 |
|---|---|---|
| `SyntaxError` | 语法错误 | 括号、冒号、引号或语法结构不符合规则。 |
| `IndentationError` | 缩进错误 | 代码块缩进不一致或缺少缩进。 |
| `NameError` | 名称错误 | 使用了未定义或当前作用域不可见的名称。 |
| `TypeError` | 类型错误 | 对不兼容类型执行操作，或参数类型不正确。 |
| `ValueError` | 值错误 | 类型可接受但值不符合要求，如 `int("abc")`。 |
| `IndexError` | 索引越界 | 使用了序列中不存在的位置。 |
| `KeyError` | 键不存在 | 用 `dict[key]` 访问不存在的键。 |
| `AttributeError` | 属性错误 | 对象没有指定属性或方法。 |
| `ModuleNotFoundError` | 模块未找到 | 包未安装、环境错误或导入路径有问题。 |
| `FileNotFoundError` | 文件未找到 | 路径错误或文件尚未创建。 |
| `ZeroDivisionError` | 除零错误 | 除数为 `0`。 |
| `Traceback` | 调用堆栈信息 | 从报错位置向上查看调用路径。 |

---

# 第一阶段：Python 基础语法（Day 1–10）

## Day 1｜Python Environment & Interpreter（环境配置）

**Core idea.** Python code is executed by an interpreter; a script is a `.py` file containing Python statements.  
Python 代码由解释器（interpreter）执行；脚本（script）是包含 Python 语句的 `.py` 文件。

**Concepts in context.** REPL 是交互式环境（interactive environment），适合快速测试一两行代码；Notebook 按单元格（cell）运行，适合实验和数据分析；正式项目通常以 `.py` 模块（module）为主。终端（terminal）用于运行 Python、安装依赖、启动程序。

```bash
python --version
python main.py
python -c "print('Hello, Python')"
python -m pip --version

# Windows launcher may be:
py --version
py main.py
```

```python
print("Hello, Python!")
print(1 + 2)
```

**Pitfalls.** 不要把自己的文件命名为 `json.py`、`random.py`、`typing.py` 等标准库名，否则可能遮蔽（shadow）真正的库。注意当前工作目录（working directory）；命令行里的 `python`、编辑器选择的解释器、虚拟环境里的解释器可能不是同一个。

**Practice (EN).** Create `hello.py`; print your project name, `sys.version`, and one simple calculation.  
**中文提示：** 创建 `hello.py`，输出项目名、Python 版本和一条简单计算结果。

**English self-check.** Can you explain the difference between a script and the REPL?

---

## Day 2｜Variables & Data Types（变量与数据类型）

**Core idea.** A variable name refers to an object, and every object has a type; some objects are mutable, others are immutable.  
变量名是对象的引用标签（reference）；每个对象都有类型（type）；对象分为可变（mutable）和不可变（immutable）。

| 类型 | 示例 | 用途 |
|---|---|---|
| `int` | `18` | 整数 |
| `float` | `3.14` | 浮点数 |
| `str` | `"hello"` | 文本 |
| `bool` | `True / False` | 布尔值 |
| `NoneType` | `None` | 表示“当前没有值” |
| `list` | `[1, 2]` | 有序、可变序列 |
| `tuple` | `(1, 2)` | 有序、不可变序列 |
| `dict` | `{"name": "Akiro"}` | 键值映射（mapping） |
| `set` | `{1, 2}` | 不重复元素集合 |

```python
name = "Akiro"
age = 20
height = 1.78
is_learning = True
result = None

print(type(name))            # <class 'str'>
print(isinstance(age, int))  # True 

number = int("42")
price = float("19.9")
text = str(123)
```

**Mutable vs immutable（可变与不可变）.** 常见不可变对象：`int`、`float`、`bool`、`str`、`tuple`；常见可变对象：`list`、`dict`、`set`。`b = a` 通常只是让两个变量引用同一个对象，不会自动复制。

```python
a = [1, 2]
b = a
b.append(3)
print(a)  # [1, 2, 3]

c = a.copy()  # Shallow copy: copies the outer list only.
c.append(4)
print(a)      # [1, 2, 3]
```

**Pitfalls.** `=` 是赋值（assignment），`==` 是比较（comparison）。`input()` 永远返回字符串；`int(3.9)` 会截断小数部分得到 `3`，不是四舍五入。浮点数有精度问题，不要直接依赖 `0.1 + 0.2 == 0.3`。判断 `None` 用 `is None`。

**Practice (EN).** Read a product price and quantity from user input, convert them to numbers, calculate the total, and print the variable types.  
**中文提示：** 读取单价和数量，转数字，算总价，并输出变量类型。

**English self-check.** Why does `b = a` not create a deep copy for a list?

---

## Day 3｜Operators & User Input（运算符与用户输入）

**Core idea.** Operators act on operands to produce results; floor division rounds down, while modulo returns the remainder.  
运算符（operator）作用于操作数（operand）产生结果；整除（floor division）向下取整，取余（modulo）返回余数。

| 类别 | 运算符 | 示例 |
|---|---|---|
| 算术 | `+ - * /` | `7 / 2 == 3.5` |
| 整除 / 取余 | `// %` | `7 // 2 == 3`，`7 % 2 == 1` |
| 幂 | `**` | `2 ** 3 == 8` |
| 比较 | `== != > < >= <=` | `age >= 18` |
| 逻辑 | `and or not` | `is_valid and is_admin` |
| 成员 | `in, not in` | `"py" in "python"` |
| 身份 | `is, is not` | `value is None` |

```python
name = input("请输入姓名：")
age = int(input("请输入年龄："))
print(f"你好，{name}。明年你 {age + 1} 岁。")
```

**Short-circuit evaluation（短路求值）.** `and` 左侧为假时不再计算右侧；`or` 左侧为真时不再计算右侧。

```python
user = None
if user is not None and user.is_active:
    print("用户可用")
```

**Pitfalls.** `/` 是普通除法，结果通常为浮点数；`//` 是向下取整，不是简单删小数。`and / or` 不一定返回 `True / False`，可能返回其中一个操作数。输入转换可能失败，例如 `int("abc")` 抛出 `ValueError`；Day 16 会处理异常。

**Practice (EN).** Input an integer; output whether it is even, whether it is in 1–100, and its remainder modulo 3.  
**中文提示：** 输入整数，输出是否偶数、是否在 1–100、除以 3 的余数。

**English self-check.** What is the difference between `/` and `//`?

---

## Day 4｜Conditional Statements（条件语句）

**Core idea.** A conditional statement selects a branch based on whether a condition evaluates to true or false.  
条件语句（conditional statement）根据条件真假选择分支（branch）；Python 用缩进（indentation）划分代码块。

```python
score = 82

if score >= 90:
    level = "A"
elif score >= 80:
    level = "B"
elif score >= 60:
    level = "C"
else:
    level = "D"

print(level)
```

**Truthy / falsy（真值 / 假值）.** 常见假值：`False, None, 0, 0.0, "", [], {}, set()`；其他大多数对象为真。

```python
items = []
if not items:
    print("列表为空")
```

**Pitfalls.** `if / elif / else` 只会执行第一个满足条件的分支。注意条件顺序：范围大的条件放前面可能导致后面永远不执行。判断空字符串用 `if not text:`；判断 `None` 用 `is None`。不要写 `if x == True`，直接写 `if x:`。

**Practice (EN).** Implement a permission check: the user must be logged in and have role `admin` or `developer`.  
**中文提示：** 用户必须已登录，且角色为 `admin` 或 `developer`，才能使用管理功能。

**English self-check.** Why can a broad condition placed first make later branches unreachable?

---

## Day 5｜For & While Loops（循环）

**Core idea.** A loop repeats a block of code; a `for` loop iterates over an iterable, while a `while` loop repeats while its condition is true.  
循环（loop）重复执行代码块；`for` 遍历可迭代对象（iterable），`while` 在条件为真时重复。

```python
for name in ["A", "B", "C"]:
    print(name)

for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 10, 2):   # 2, 4, 6, 8
    print(i)
```

```python
count = 0
while count < 3:
    print(count)
    count += 1
```

```python
for number in range(10):
    if number == 2:
        continue  # Skip the current iteration.
    if number == 7:
        break     # Exit the loop.
    print(number)
```

`break` 跳出当前循环；`continue` 跳过本轮；`pass` 是占位语句。用 `enumerate(names, start=1)` 同时获取索引和值。

**Pitfalls.** `range(start, stop)` 不包含 `stop`。`while` 必须有退出条件，否则可能无限循环（infinite loop）。不建议遍历列表时直接删除元素；可构造新列表或遍历副本。遍历字典用 `for key, value in data.items():`。

**Practice (EN).** Count even numbers and their sum from 1–100; then implement a password prompt with at most 3 attempts using `while`.  
**中文提示：** 统计 1–100 偶数和总和；再用 `while` 实现最多 3 次密码输入。

**English self-check.** When should you use `for` instead of `while`?

---

## Day 6｜Lists, Indexing & Slicing（列表、索引与切片）

**Core idea.** A list is a mutable sequence; indexing accesses one item, while slicing creates a new sequence containing selected items.  
列表（list）是可变序列（mutable sequence）；索引（index）访问单个元素；切片（slicing）创建包含选中元素的新序列。

```python
items = ["kick", "snare", "hat"]

items.append("clap")          # Append one item to the end.
items.extend(["tom", "rim"])  # Append all items from another iterable.
items.insert(0, "sub")        # Insert at index 0.
items.remove("hat")           # Remove the first matching value.
last = items.pop()            # Remove and return the last item.
length = len(items)
```

```python
numbers = [10, 20, 30, 40, 50]

numbers[0]       # 10
numbers[-1]      # 50
numbers[1:4]     # [20, 30, 40]
numbers[:3]      # [10, 20, 30]
numbers[::2]     # [10, 30, 50]
numbers[::-1]    # reversed copy
```

切片格式是 `sequence[start:stop:step]`，`stop` 不包含在结果中。

```python
numbers = [3, 1, 2]
new_numbers = sorted(numbers)  # returns a new list
numbers.sort()                 # in-place modification
numbers.sort(reverse=True)
```

```python
original = [[1, 2], [3, 4]]
shallow = original.copy()  # copies the outer list only

import copy
deep = copy.deepcopy(original)  # recursively copies inner objects
```

**Pitfalls.** 索引从 `0` 开始，负索引从末尾倒数。`append([1, 2])` 把整个列表作为一个元素；`extend([1, 2])` 逐个追加。`sort()` 原地修改并返回 `None`，不要写 `items = items.sort()`。浅拷贝（shallow copy）不会复制内部嵌套可变对象。

**Practice (EN).** Maintain a task list: add tasks, complete/remove tasks, sort alphabetically, print the first three items.  
**中文提示：** 维护待处理任务列表，支持添加、完成删除、排序、打印前三项。

**English self-check.** What is the difference between `append` and `extend`?

---

## Day 7｜Tuples, Unpacking & Jupyter（元组、解包与 Notebook）

**Core idea.** A tuple is an immutable sequence; unpacking assigns its elements to multiple variables.  
元组（tuple）是有序、不可变序列；解包（unpacking）把元素赋给多个变量。

```python
point = (10, 20)
print(point[0])

x, y = point  # Unpack the tuple into two variables.
print(x, y)

single = (1,)  # A trailing comma is required for a one-item tuple.
```

```python
name, age = ("Akiro", 20)
first, *middle, last = [1, 2, 3, 4, 5]

left, right = 10, 20
left, right = right, left  # Swap values using tuple unpacking.
```

**Jupyter Notebook.** 代码按 cell（单元格）执行，适合实验和快速验证。Cell 执行顺序可能与页面顺序不同，因此可能“看起来有值，重启后却报错”。正式应用逻辑建议整理进 `.py` 模块（module），再由脚本或 Notebook 导入。

**Pitfalls.** 元组本身不可变，但如果内部包含列表，该列表仍可修改。单元素元组必须写 `(value,)`。解包时左右数量要匹配；`*rest` 可接收剩余元素。

**Practice (EN).** Write a function that receives a coordinate tuple `(x, y)` and returns a new moved coordinate without mutating the original.  
**中文提示：** 接收坐标元组，返回移动后的新坐标，不修改原数据。

**English self-check.** Why is `(1)` not a one-item tuple?

---

## Day 8｜Dictionaries & Key-Value Pairs（字典与键值对）

**Core idea.** A dictionary stores key-value pairs; keys must be hashable.  
字典（dictionary）保存键值对（key-value pairs）；键（key）必须是可哈希对象（hashable），如字符串、整数、元组；列表和字典不能作为键。

```python
user = {
    "name": "Akiro",
    "role": "developer",
    "active": True,
}

user["name"]                 # returns 'Akiro'; raises KeyError if the key is missing
user.get("email")            # returns None if missing
user.get("level", "basic")   # returns a default value if missing

user["level"] = "advanced"
user.update({"active": False, "city": "Brisbane"})

"name" in user               # checks keys, not values
user.keys()
user.values()
user.items()
```

```python
# continues from the previous block (reuses `user`)
for key, value in user.items():
    print(key, value)
```

```python
words = ["python", "agent", "python", "api"]
counts = {}

for word in words:
    counts[word] = counts.get(word, 0) + 1

print(counts)
```

**Pitfalls.** `"name" in user` 判断的是键，不是值。`user["missing"]` 可能抛出 `KeyError`；不确定时用 `get()`。`dict.get()` 只读取，不会自动写入默认值。字典是可变对象；传入函数并修改，外部引用也会看到修改。

**Practice (EN).** Store a user profile in a dictionary; support updating a nickname, reading a default level, and iterating over all fields.  
**中文提示：** 用字典保存用户资料，支持更新昵称、读取默认等级、遍历字段。

**English self-check.** Why must dictionary keys be hashable?

---

## Day 9｜Sets & Set Operations（集合与集合运算）

**Core idea.** A set stores unique hashable elements and supports union, intersection, and difference.  
集合（set）保存不重复的可哈希元素，支持并集（union）、交集（intersection）、差集（difference）。

```python
tags = {"python", "agent", "api"}
tags.add("llm")
tags.discard("missing")  # no error if missing

"python" in tags
unique_tags = set(["a", "b", "a"])  # {'a', 'b'} — display order may differ
```

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a | b)  # union: {1, 2, 3, 4, 5} (order may differ)
print(a & b)  # intersection: {3}
print(a - b)  # difference: {1, 2}
print(a ^ b)  # symmetric difference: {1, 2, 4, 5} (order may differ)
```

**Pitfalls.** 空集合必须写 `set()`；`{}` 是空字典。集合元素必须可哈希，不能直接放列表或字典。`remove(x)` 在元素不存在时报错；`discard(x)` 不报错。去重后顺序不应被当作稳定契约；需要保留原顺序时可用 `dict.fromkeys(items)`。

**Practice (EN).** Compare two sets of user IDs; find common users, users only in the first set, and all users across both sets.  
**中文提示：** 比较两组用户 ID，找共同用户、只在第一组出现的用户、两组总共出现过的用户。

**English self-check.** What is the difference between `remove` and `discard`?

---

## Day 10｜Data Structures Review（数据结构复习）

**Core idea.** Choose a data structure based on the operations your program needs: ordering, lookup, modification, or de-duplication.  
根据程序需要的操作选择数据结构：顺序、查找、修改、去重。

| 需求 | 优先考虑 | 原因 |
|---|---|---|
| 有序的一组数据，需要修改 | `list` | 有序、可变 |
| 固定结构，如坐标、RGB | `tuple` | 有序、不可变 |
| 按名称查配置或用户信息 | `dict` | 键值映射 |
| 去重、判断成员、集合比较 | `set` | 元素不重复，成员测试方便 |

```python
students = {
    "Mika": [88, 92, 79],
    "Ren": [75, 81, 90],
    "Akiro": [95, 91, 96],
}

for name, scores in students.items():
    average = sum(scores) / len(scores)
    print(f"{name}: 平均分 {average:.1f}")
```

**Extension（扩展）.** 找出平均分最高的学生；把不及格学生放入集合；处理没有成绩的学生，避免除以零（division by zero）。

**Practice (EN).** Extend the grade manager above and handle empty score lists safely.  
**中文提示：** 扩展成绩管理，安全处理空成绩列表。

**English self-check.** Why is a `set` a good choice for de-duplication?

---

# 第二阶段：字符串、函数与程序组织（Day 11–20）

## Day 11｜String Operations（字符串操作）

**Core idea.** Strings are immutable sequences of Unicode characters; string methods return new strings instead of modifying the original.  
字符串（string）是不可变的 Unicode 字符序列；字符串方法返回新字符串，不修改原对象。

```python
text = "  Hello Python Agent  "

text.strip()                 # remove leading/trailing whitespace
text.lower()
text.upper()
text.replace("Python", "AI")
text.startswith("  Hello")
text.endswith("Agent  ")
"Python" in text
```

```python
csv_line = "python,agent,api"
parts = csv_line.split(",")
result = " | ".join(parts)

lines = "first\nsecond\nthird".splitlines()
```

```python
word = "Python"
print(word[0])    # P
print(word[-1])   # n
print(word[1:4])  # yth

name = "Akiro"
score = 95.5
print(f"{name} 的分数是 {score:.1f}")
```

**Pitfalls.** 字符串不可变；`replace()`、`strip()` 返回新字符串。`split()` 默认按连续空白分割；传入分隔符时按指定字符串分割。拼接大量字符串时先收集到列表，再用 `"".join(parts)`。外部输入要留意空白、大小写、换行符和编码（encoding）。

**Practice (EN).** Input a comma-separated skill string; strip whitespace, lowercase it, split it, de-duplicate, and join it again.  
**中文提示：** 输入逗号分隔技能字符串，清空白、转小写、拆分、去重、重新拼接。

**English self-check.** Why does `text.strip()` not change `text` itself?

---

## Day 12｜Functions & Return Values（函数与返回值）

**Core idea.** A function groups reusable logic; the `return` statement sends a value back to the caller.  
函数（function）封装可复用逻辑；`return` 把值返回给调用方（caller）。

```python
def greet(name):
    return f"Hello, {name}!"

message = greet("Akiro")
print(message)
```

`return` 结束函数并返回结果；`print()` 只显示内容，不等于返回结果。没有显式 `return` 的函数默认返回 `None`。

```python
def create_user(name, role="user"):
    return {"name": name, "role": role}

create_user("Mika")
create_user(name="Ren", role="admin")
```

```python
def calculate_total(price: float, quantity: int) -> float:
    """Calculate the total price."""
    return price * quantity
```

类型提示（type hints）表达预期类型，改善编辑器提示和静态检查；普通 Python 运行时通常不会自动强制执行。

**Pitfalls.** 区分形参（parameter，定义时）和实参（argument，调用时）。需要给调用方使用的值应 `return`，不要只 `print`。不要用可变对象作为默认参数：`def f(items=[]): ...`；默认参数对象会在函数定义时创建并被重复使用。

**Practice (EN).** Write `normalize_name(name)` and `calculate_average(numbers)`; handle an empty list.  
**中文提示：** 写 `normalize_name` 去空格并首字母大写；写 `calculate_average` 处理空列表。

**English self-check.** What does a function return if it has no `return` statement?

---

## Day 13｜Advanced Function Parameters（函数进阶）

**Core idea.** `*args` collects extra positional arguments, while `**kwargs` collects extra keyword arguments.  
`*args` 收集额外的位置参数（positional arguments），`**kwargs` 收集额外的关键字参数（keyword arguments）。

```python
def request_model(prompt, model="default", temperature=0.7):
    return {
        "prompt": prompt,
        "model": model,
        "temperature": temperature,
    }

request_model("Hello")
request_model("Hello", model="fast", temperature=0.2)
```

```python
def inspect_call(*args, **kwargs):
    print("位置参数：", args)      # tuple
    print("关键字参数：", kwargs)  # dict

inspect_call(1, 2, mode="fast", debug=True)
```

```python
values = [1, 2, 3]
options = {"model": "fast", "temperature": 0.2}
# some_function(*values, **options)
```

**Scope and closure（作用域与闭包）.**

```python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment

counter = make_counter()
print(counter())  # 1
print(counter())  # 2
```

局部变量（local variable）只在函数局部作用域内有效；`nonlocal` 修改外层非全局函数作用域中的变量；`global` 声明使用模块级变量，但业务代码通常应通过参数和返回值传递状态。

**Pitfalls.** 默认参数优先使用不可变值，例如 `None`，再在函数内部创建列表或字典。函数内部赋值变量通常会创建局部变量，不要误以为自动修改外部同名变量。

**Practice (EN).** Write `build_config(model="default", **overrides)` that creates a default config and allows overrides.  
**中文提示：** 生成默认配置字典，并允许调用方覆盖部分配置。

**English self-check.** What is collected by `*args` and what by `**kwargs`?

---

## Day 14｜Modules, Packages & Entry Points（模块、包与程序入口）

**Core idea.** A module is a Python file; a package organizes related modules; an entry point defines where an application starts.  
模块（module）是 Python 文件；包（package）组织相关模块；入口（entry point）定义程序从哪里开始。

```text
my_project/
├── main.py
├── config.py
└── utils.py
```

```python
# utils.py
def slugify(text):
    return text.strip().lower().replace(" ", "-")
```

```python
# main.py
from utils import slugify
print(slugify("Hello Python"))
```

包结构示例：

```text
my_project/
├── main.py
└── app/
    ├── __init__.py
    ├── config.py
    └── services.py
```

```python
from app.config import settings
from app.services import run_task
```

```python
def main():
    print("程序入口")

if __name__ == "__main__":  # Run only when executed directly.
    main()
```

直接运行文件时 `__name__` 是 `"__main__"`；作为模块导入时是模块名。入口保护可避免导入模块时意外执行主程序逻辑。

**Pitfalls.** 导入时会执行模块顶层代码，不要在顶层启动服务、发请求或执行昂贵任务。避免循环导入（circular import）。不要把项目文件命名为 `email.py`、`typing.py`、`json.py`。运行方式和当前工作目录会影响模块搜索路径。

**Practice (EN).** Split the grade manager into `data.py`, `stats.py`, and `main.py`.  
**中文提示：** 把成绩管理拆成数据、统计函数和入口。

**English self-check.** Why do we use `if __name__ == "__main__":`?

---

## Day 15｜File I/O, Paths & JSON（文件读写、路径与 JSON）

**Core idea.** Use a context manager to manage resources and ensure files are closed after use.  
使用上下文管理器（context manager）管理资源，确保文件使用后关闭。

```python
from pathlib import Path

path = Path("notes.txt")

with path.open("w", encoding="utf-8") as file:
    file.write("Python notes\n")

with path.open("r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

| 模式 | 含义 |
|---|---|
| `"r"` | 读取，文件必须存在 |
| `"w"` | 写入，覆盖原内容；不存在则创建 |
| `"a"` | 追加到末尾 |
| `"x"` | 独占创建，文件已存在则失败 |
| `"b"` | 二进制模式，如 `"rb"` |

```python
from pathlib import Path

project_dir = Path("data")
project_dir.mkdir(parents=True, exist_ok=True)

file_path = project_dir / "records.txt"
print(file_path.exists())
print(file_path.suffix)
```

```python
import json
from pathlib import Path

state = {"user": "Akiro", "turns": 3}
path = Path("state.json")

path.write_text(
    json.dumps(state, ensure_ascii=False, indent=2),
    encoding="utf-8",
)

loaded = json.loads(path.read_text(encoding="utf-8"))
```

**Pitfalls.** 文本文件显式指定 `encoding="utf-8"`。`"w"` 会覆盖文件。相对路径相对于当前工作目录，不一定相对于当前 `.py` 文件。处理用户上传文件或大文件时，要考虑大小、格式、权限和异常。

**Practice (EN).** Save a dictionary as JSON, read it back, and confirm Chinese text is not garbled and the loaded type is still `dict`.  
**中文提示：** 字典保存为 JSON 再读回，确认中文不乱码且类型仍是字典。

**English self-check.** Why is `with open(...)` safer than manually calling `close()`?

---

## Day 16｜Exception Handling（异常处理）

**Core idea.** Handle expected exceptions explicitly; raise an exception when an operation cannot proceed safely.  
显式处理预期异常（exception）；当操作无法安全继续时，主动抛出（raise）异常。

```python
try:
    age = int(input("请输入年龄："))
except ValueError:
    print("请输入有效整数")
else:
    print(f"年龄：{age}")
finally:
    print("输入流程结束")
```

`try` 放可能出错的代码；`except` 捕获并处理指定异常；`else` 只有无异常时执行；`finally` 无论是否异常通常都会执行，适合清理资源。

```python
def withdraw(balance: float, amount: float) -> float:
    if amount <= 0:
        raise ValueError("取款金额必须大于 0")
    if amount > balance:
        raise ValueError("余额不足")
    return balance - amount
```

```python
class ToolExecutionError(Exception):
    """Tool execution failed."""


def run_tool():
    raise ToolExecutionError("工具返回了无效结果")
```

**Pitfalls.** 尽量捕获具体异常，如 `ValueError`、`FileNotFoundError`，不要随手裸 `except:`。不要静默吞掉异常（silently swallow exceptions）。`except Exception as exc:` 可用于应用边界兜底，但不要掩盖内部可预见问题。异常信息不要包含密钥、令牌或完整敏感输入。

**Agent scenario.** 模型 API、工具调用、文件读取、JSON 解析都可能失败。区分输入无效、网络超时（timeout）、服务端错误、权限错误、模型输出格式错误、工具自身错误；不同错误可能需要不同重试策略（retry strategy）。

**Practice (EN).** Write a JSON reader: return a default dict if the file is missing; give a clear error if JSON is corrupted.  
**中文提示：** 文件不存在返回默认字典；JSON 损坏时给出清晰错误。

**English self-check.** When should you raise an exception instead of printing an error?

---

## Day 17｜Comprehensions（推导式）

**Core idea.** A comprehension creates a new collection from an iterable and can optionally filter items.  
推导式（comprehension）从可迭代对象创建新集合，可选地过滤元素。

```python
squares = [x * x for x in range(5)]

positive = [x for x in [-2, -1, 0, 1, 2] if x > 0]

labels = ["admin" if score >= 90 else "user" for score in [95, 70, 88]]
```

```python
names = ["Mika", "Ren"]
name_lengths = {name: len(name) for name in names}
unique_lengths = {len(name) for name in names}
```

**Pitfalls.** 推导式适合简单转换和过滤；嵌套太多降低可读性，复杂逻辑应改用普通循环或函数。推导式会创建新容器；处理大数据时考虑内存。`[func(x) for x in items]` 立即计算所有结果；生成器表达式（generator expression）是惰性计算（lazy evaluation）。

**Practice (EN).** From a list of filenames, filter `.py` files and build a dict mapping filename to its length.  
**中文提示：** 筛选 `.py` 文件，生成“文件名 → 长度”的字典。

**English self-check.** When is a comprehension less readable than a normal loop?

---

## Day 18｜Iterators & Generators（迭代器与生成器）

**Core idea.** An iterator produces values one at a time; a generator is a convenient way to create an iterator using `yield`.  
迭代器（iterator）一次产出一个值；生成器（generator）用 `yield` 方便地创建迭代器。

- 可迭代对象（iterable）：能被 `for` 遍历，如列表、字符串、字典、文件对象。
- 迭代器（iterator）：持有迭代状态，可通过 `next()` 逐个产出值；耗尽后抛出 `StopIteration`。

```python
items = ["a", "b", "c"]
iterator = iter(items)

print(next(iterator))  # a
print(next(iterator))  # b
```

```python
def count_up_to(limit):
    number = 1
    while number <= limit:
        yield number  # Produce a value and pause.
        number += 1

for value in count_up_to(3):
    print(value)
```

```python
squares = (x * x for x in range(1_000_000))
```

**Why it matters for agents.** 大文件、长列表、日志流可逐步处理，减少内存占用。流式输出（streaming）与“逐步产出内容”概念相通；具体模型 SDK 的流式接口仍需按对应 API 使用。生成器通常只能从当前位置继续消费；想重复遍历时，需要重新创建生成器或保存数据。

**Pitfalls.** `return` 结束函数；`yield` 暂停并产出值。生成器被遍历耗尽后不能自动从头开始。需要索引、随机访问或重复遍历时，列表通常更合适。

**Practice (EN).** Write a generator that reads a text file line by line and skips empty lines without calling `read()` on the whole file.  
**中文提示：** 逐行读取文本文件并跳过空行，不要一次性 `read()` 整个文件。

**English self-check.** What happens after a generator is exhausted?

---

## Day 19｜Lambda & Higher-Order Functions（匿名函数与高阶函数）

**Core idea.** A higher-order function accepts another function as an argument or returns a function.  
高阶函数（higher-order function）接收函数作为参数，或返回一个函数。

```python
square = lambda x: x * x
print(square(5))
```

`lambda` 适合简短、单表达式函数；包含多步业务逻辑时应使用 `def`。

```python
numbers = [5, 2, 8, 1]

sorted_numbers = sorted(numbers)
users = [
    {"name": "Mika", "score": 90},
    {"name": "Ren", "score": 82},
]
ranked = sorted(users, key=lambda user: user["score"], reverse=True)
```

```python
numbers = [1, 2, 3, 4]

squares = list(map(lambda x: x * x, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))
```

很多情况下列表推导式更直观：

```python
# continues from the previous block (reuses `numbers`)
squares = [x * x for x in numbers]
evens = [x for x in numbers if x % 2 == 0]
```

**Pitfalls.** `map()` 和 `filter()` 在 Python 3 返回迭代器；需要列表时显式 `list(...)`。`sorted(data, key=...)` 返回新列表；`data.sort(key=...)` 原地排序。`lambda` 不是必须使用的高级技巧，可读性比写法短更重要。

**Practice (EN).** Sort a list of user dicts by `score`; then filter users whose `active` field is true.  
**中文提示：** 按 `score` 排序用户字典列表；筛选启用状态为真的用户。

**English self-check.** What makes a function “higher-order”?

---

## Day 20｜Mini Project: Command-Line Task Manager（命令行任务清单）

**Core idea.** A small application combines data structures, control flow, functions, input validation, and data persistence.  
小型应用组合数据结构、控制流程、函数、输入校验（input validation）和数据持久化（persistence）。

要求：

1. 用列表保存多个任务，每个任务用字典表示：`{"title": "Review Python", "done": False}`。
2. 写函数实现新增、列出、完成任务。
3. 用 `while` 循环显示菜单（menu），读取用户选择。
4. 用 `if` 分发不同操作。
5. 对用户输入做校验，并捕获合理异常。
6. 将任务保存到 JSON 文件，程序启动时读取历史数据。

```python
from pathlib import Path
import json

DATA_FILE = Path("tasks.json")


def load_tasks():
    if not DATA_FILE.exists():
        return []
    return json.loads(DATA_FILE.read_text(encoding="utf-8"))


def save_tasks(tasks):
    DATA_FILE.write_text(
        json.dumps(tasks, ensure_ascii=False, indent=2),
        encoding="utf-8",
    )


def add_task(tasks, title):
    tasks.append({"title": title, "done": False})


def main():
    tasks = load_tasks()
    add_task(tasks, "Review Python fundamentals")
    save_tasks(tasks)


if __name__ == "__main__":  # Run only when executed directly.
    main()
```

**补全提醒.** 这是骨架。自己补全交互菜单、完成任务和错误处理。真实项目中的 `load_tasks()` 还应处理 JSON 损坏、权限不足、文件读取失败等情况。

**Practice (EN).** Complete the CLI task manager with menu, validation, and persistence.  
**中文提示：** 补全命令行菜单、输入校验和 JSON 持久化。

**English self-check.** Which parts are application logic and which parts are persistence?

---

# 第三阶段：面向对象、项目环境与常用库（Day 21–30）

## Day 21｜Classes, Objects & Attributes（类、对象与属性）

**Core idea.** A class defines the structure and behavior of objects; an instance is a concrete object created from that class.  
类（class）定义对象的结构和行为；实例（instance）是根据类创建的具体对象。

- 属性（attribute）：对象保存的数据。
- 方法（method）：定义在类里的函数。
- `self`：指向当前实例的参数名，调用实例方法时由 Python 自动传入。

```python
class Agent:
    def __init__(self, name: str, model: str):
        self.name = name
        self.model = model

    def describe(self):
        return f"{self.name} uses {self.model}"

agent = Agent("ResearchAgent", "example-model")
print(agent.describe())
```

**Pitfalls.** `__init__` 是初始化方法（initializer），不是创建对象本身的全部过程。实例方法的第一个参数通常写 `self`，调用时不需要手动传入。类属性（class attribute）由类及实例共享访问；实例属性通常通过 `self.xxx` 保存。

**Practice (EN).** Define a `Task` class with `title`, `done`, and a `complete()` method.  
**中文提示：** 定义 `Task` 类，包含标题、完成状态和完成方法。

**English self-check.** What is the difference between a class and an instance?

---

## Day 22｜Inheritance & Composition（继承与组合）

**Core idea.** Inheritance models an is-a relationship, while composition models a has-a relationship.  
继承（inheritance）表达“是一种”（is-a）；组合（composition）表达“拥有/使用”（has-a）。

```python
class BaseAgent:
    def __init__(self, name: str):
        self.name = name

    def run(self):
        raise NotImplementedError


class ResearchAgent(BaseAgent):
    def run(self):
        return f"{self.name} is researching"
```

```python
# continues from the previous block (reuses ResearchAgent)
class LoggingAgent(ResearchAgent):
    def run(self):
        result = super().run()
        print("Agent finished")
        return result
```

`super()` 常用于调用父类实现（parent implementation），而不是直接写死父类名称。

```python
class Tool:
    def execute(self, query: str) -> str:
        return f"Searching: {query}"


class Assistant:
    def __init__(self, tool: Tool):
        self.tool = tool

    def answer(self, query: str) -> str:
        return self.tool.execute(query)
```

**Pitfalls.** 不要为了复用几行代码建立很深的继承层级。子类重写（override）方法时，尽量保持与父类一致的输入、输出约定。组合通常比复杂继承更灵活。

**Practice (EN).** Design an `Agent` that holds a `SearchTool` through composition and uses it in `run()`.  
**中文提示：** 用组合让 Agent 持有 SearchTool，并在 `run()` 中使用。

**English self-check.** Why might composition be better than deep inheritance?

---

## Day 23｜Encapsulation, Properties & Dataclasses（封装、属性与数据类）

**Core idea.** Encapsulation protects an object's invariants; a property provides controlled access to an attribute.  
封装（encapsulation）保护对象的不变量（invariant）；属性访问器（property）提供受控的属性访问。

Python 常见约定：

- `name`：公开属性。
- `_internal`：约定为内部使用，不建议外部直接依赖。
- `__name`：触发名称改写（name mangling），主要用于避免子类命名冲突，不是绝对安全私有。

```python
class User:
    def __init__(self, age: int):
        self.age = age          # go through the setter so the invariant holds

    @property
    def age(self) -> int:
        return self._age

    @age.setter
    def age(self, value: int):
        if value < 0:
            raise ValueError("age cannot be negative")
        self._age = value

User(-5)  # raises ValueError: age cannot be negative
```

```python
from dataclasses import dataclass

@dataclass
class Message:
    role: str
    content: str
    tool_call_id: str | None = None

message = Message(role="user", content="Hello")
```

`@dataclass` 自动生成常见数据对象方法，减少样板代码（boilerplate）。`str | None` 是 Python 3.10+ 的联合类型写法；`list[int]` 这类内置泛型写法要求 Python 3.9+。

**Pitfalls.** 封装不是把所有属性都改成 `_xxx`；核心是明确哪些状态允许外部修改，以及如何保证数据有效。属性校验应放在数据边界处，不要在每个调用点重复散落相同校验。只承载结构化数据的类优先考虑 `dataclass` 或 Pydantic 模型。

**Practice (EN).** Define a `ToolResult` dataclass with `success`, `data`, and `error`; decide how fields should be set on success and failure.  
**中文提示：** 定义 `ToolResult` 数据类，思考成功和失败时字段如何设置。

**English self-check.** What invariant does a property setter help protect?

---

## Day 24｜Modular Design & Project Structure（模块化设计与项目结构）

**Core idea.** Modular design separates responsibilities and reduces coupling between components.  
模块化设计（modular design）分离职责（separation of concerns），降低组件间耦合（coupling）。

```text
agent_project/
├── pyproject.toml
├── README.md
├── .env.example
├── src/
│   └── agent_app/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── models.py
│       ├── services/
│       │   ├── __init__.py
│       │   └── agent.py
│       └── tools/
│           ├── __init__.py
│           └── search.py
└── tests/
    └── test_agent.py
```

职责建议：

- `main.py`：程序入口，只负责启动和组装依赖（assemble dependencies）。
- `config.py`：读取和组织配置。
- `models.py`：数据结构、输入输出模型。
- `services/`：应用业务流程，如 Agent 主循环。
- `tools/`：可被 Agent 调用的具体工具。
- `tests/`：自动化测试。

**Design principles.** 一个模块尽量有一个清晰职责；通过函数参数传递依赖（dependency injection），不要到处读取全局状态；区分配置、业务逻辑、外部接口和数据模型；避免循环导入；可复用逻辑放模块里，不要复制粘贴。

**Practice (EN).** Split the Day 20 task manager into `storage.py`, `tasks.py`, and `cli.py`; importing modules must not start the CLI.  
**中文提示：** 拆成存储、任务逻辑、命令行；导入模块时不能自动启动交互。

**English self-check.** What is a side effect during import?

---

## Day 25｜Virtual Environments & Dependencies（虚拟环境与依赖）

**Core idea.** A virtual environment isolates project dependencies so that projects can use different package versions safely.  
虚拟环境（virtual environment）隔离项目依赖（dependencies），让不同项目安全使用不同包版本。

```bash
# In the project directory
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Windows cmd
.venv\Scripts\activate.bat

# macOS / Linux
source .venv/bin/activate

deactivate
```

```bash
python -m pip install requests
python -m pip list
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```

推荐使用 `python -m pip`，这样 pip 对应当前 `python` 解释器，降低装错环境的概率。

**Pitfalls.** 运行程序和安装包必须使用同一个环境的 Python。`.venv/` 通常不提交到 Git；提交依赖声明文件即可。`requirements.txt` 是常见冻结清单；现代项目也可用 `pyproject.toml` 管理项目和依赖。不要把 API Key、密码、访问令牌提交进 Git。

**Practice (EN).** Create a virtual environment, install a third-party package, and run `python -m pip show <package>` to confirm its location.  
**中文提示：** 新建虚拟环境，安装第三方库，用 `pip show` 确认安装位置属于当前 `.venv`。

**English self-check.** Why can one project break if another project upgrades a shared package globally?

---

## Day 26｜Imports & Python Libraries（导入与 Python 库）

**Core idea.** The Python standard library ships with Python; third-party packages must be installed into the active environment.  
标准库（standard library）随 Python 提供；第三方包（third-party packages）必须安装到当前激活环境。

```python
import json
import pathlib
from datetime import datetime, timezone
from collections import Counter

import pandas as pd  # third-party package, not part of the standard library
```

导入建议：

- 优先明确导入路径，避免 `from module import *`。
- 常见顺序：标准库 → 第三方库 → 项目内导入；各组之间空一行。
- 不要仅因为某个库流行就安装；先判断标准库是否足够。
- 导入错误时检查解释器、虚拟环境、包名、模块文件名和项目目录结构。

| 模块 | 用途 |
|---|---|
| `json` | JSON 序列化与反序列化 |
| `pathlib` | 跨平台路径处理 |
| `os` | 环境变量、操作系统接口 |
| `datetime` | 日期和时间 |
| `logging` | 记录程序运行信息 |
| `asyncio` | 异步任务与事件循环 |
| `typing` | 类型标注 |
| `dataclasses` | 数据类 |
| `collections` | `Counter`、`defaultdict` 等容器工具 |

**Practice (EN).** Without third-party packages, use `json`, `pathlib`, and `datetime` to create a simple run-log file.  
**中文提示：** 不安装第三方库，用标准库完成简单运行记录文件。

**English self-check.** How do you know whether a package is standard library or third-party?

---

## Day 27｜Pandas & Matplotlib（数据分析与可视化）

**Core idea.** A `DataFrame` is a two-dimensional tabular data structure; use it to inspect, filter, group, and aggregate data.  
`DataFrame` 是二维表格数据结构；用于查看、筛选（filter）、分组（group）和聚合（aggregate）数据。

> 对 AI Agent 应用开发而言，本节优先级低于函数、模块、异常、JSON、HTTP 和异步编程。

```python
import pandas as pd  # third-party package, not part of the standard library

frame = pd.read_csv("data.csv")

frame.head()
frame.info()
frame.describe()
frame.columns

names = frame["name"]
active_users = frame.loc[frame["active"]]  # Boolean mask.
# If the column contains nullable values, handle missing values before filtering.

summary = frame.groupby("role")["score"].mean()
frame["score"] = frame["score"].fillna(0)
```

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y = [2, 4, 3, 5]

plt.plot(x, y, marker="o")
plt.title("Example Trend")
plt.xlabel("X")
plt.ylabel("Y")
plt.grid(True)
plt.tight_layout()
plt.savefig("trend.png", dpi=150)
plt.show()
```

**Memory points.** Pandas 核心对象是 `Series`（一维）和 `DataFrame`（二维表格）。筛选、清洗（cleaning）、分组、聚合是常见操作。绘图前明确横轴、纵轴、单位和数据范围。真实数据常有缺失值（missing values）、重复值、错误类型。

**Practice (EN).** Read a CSV, count each category, calculate average scores, and draw a line or bar chart.  
**中文提示：** 读取 CSV，统计类别数量和平均分，绘制折线图或柱状图。

**English self-check.** What is the difference between `Series` and `DataFrame`?

---

## Day 28｜Mini Project: Expense Tracker（记账本）

**Core idea.** A transaction records a financial event; persistence keeps transaction data available across program runs.  
交易流水（transaction）记录财务事件；持久化（persistence）让数据跨程序运行保留。

推荐数据结构：

```python
transaction = {
    "type": "expense",
    "amount": 29.9,
    "category": "food",
    "note": "lunch",
    "date": "2026-11-11",
}
```

功能拆分：

1. 添加收入（income）或支出（expense）。
2. 列出所有流水。
3. 按类别统计支出。
4. 计算总收入、总支出和余额（balance）。
5. 保存 / 加载 JSON。
6. 对金额、日期、交易类型做输入校验。

**Design advice.** 先用函数实现业务逻辑，例如 `add_transaction()`、`calculate_balance()`、`summarize_by_category()`；再决定是否有必要用类组织状态。不要为了“练面向对象”强行把每个函数包装成类。

**Precision note.** 入门可用 `float`；真实金额计算应考虑 `decimal.Decimal` 或以“分”为单位的整数，避免二进制浮点数精度误差。

**Practice (EN).** Implement a pure in-memory version first, then add JSON persistence, then add delete/update.  
**中文提示：** 先实现纯内存版本，再加 JSON 持久化，最后增加删除或修改。

**English self-check.** Which fields need validation before saving a transaction?

---

## Day 29｜Random Numbers & Binary Search（随机数与二分查找）

**Core idea.** Binary search requires sorted data and halves the search interval at each step.  
二分查找（binary search）要求数据有序（sorted），每一步把搜索区间（search interval）缩小一半。

```python
import random

answer = random.randint(1, 100)  # includes 1 and 100

while True:
    try:
        guess = int(input("猜一个 1–100 的整数："))
    except ValueError:
        print("请输入整数")
        continue

    if guess < answer:
        print("太小了")
    elif guess > answer:
        print("太大了")
    else:
        print("猜对了")
        break
```

```python
def binary_search(numbers: list[int], target: int) -> int:
    left = 0
    right = len(numbers) - 1

    while left <= right:
        middle = (left + right) // 2

        if numbers[middle] == target:
            return middle
        if numbers[middle] < target:
            left = middle + 1
        else:
            right = middle - 1

    return -1

values = [1, 3, 5, 7, 9, 11]
print(binary_search(values, 7))  # 3
```

**Complexity intuition.** 线性查找（linear search）通常 `O(n)`；二分查找 `O(log n)`。排序本身也有成本；只查一次时，未必值得先排序再二分。

**Pitfalls.** 边界更新必须排除已检查过的 `middle`，否则可能无限循环。空列表和目标不存在时应返回明确结果。未排序数据不能直接二分。若列表有重复目标值，这个实现返回其中一个匹配位置，不保证是第一个。

**Practice (EN).** Test `binary_search()` with empty list, single element, target at ends, missing target, and duplicate values.  
**中文提示：** 测试空列表、单元素、首尾目标、不存在目标、重复元素。

**English self-check.** Why must the input be sorted for binary search?

---

## Day 30｜Review & Next Steps（总结与下一步）

**Core idea.** Writing code is only one part of software development; testing, debugging, and maintainability matter too.  
写代码只是软件开发的一部分；测试（testing）、调试（debugging）和可维护性（maintainability）同样重要。

课程结束后，你应该能：

- 写变量、条件、循环和函数。
- 使用列表、元组、字典、集合组织数据。
- 读写文件、处理 JSON 和异常。
- 把代码拆成模块，使用虚拟环境和第三方库。
- 使用类表达有状态对象，完成小型命令行程序。
- 看懂简单数据处理代码和基础算法。

**Do not misjudge mastery.** 完成 30 节视频代表你接触过这些主题，不等于已经能独立写出可靠项目。接下来最有效的方式不是继续堆视频，而是用 Python 写一个稍微真实的项目，并在过程中补齐知识缺口。

推荐下一步顺序：

1. **Python engineering basics（工程基础）**：类型提示、代码风格、日志、测试、项目结构。
2. **Data and APIs（数据与接口）**：JSON、HTTP、REST API、超时、状态码、重试。
3. **Async programming（异步编程）**：`async` / `await`、`asyncio`、并发 I/O。
4. **Data validation（数据校验）**：Pydantic、输入模型、输出模型、Schema。
5. **Agent applications（Agent 应用）**：LLM API、工具调用、工具结果验证、状态管理、错误恢复。
6. **Service development（服务化）**：FastAPI、数据库、认证、部署和可观测性。

**English self-check.** Can you explain what you can build now, and what you still need to learn?

---

# 面向 AI Agent 开发的额外必修补充

## P0｜JSON: Data Exchange Between Models & Tools（模型与工具之间的数据格式）

**Core idea.** JSON is a lightweight data-interchange format commonly used to exchange structured data between clients and services.  
JSON 是轻量级数据交换格式（data-interchange format），常用于客户端和服务之间交换结构化数据。

```python
import json

payload = {
    "tool": "search",
    "arguments": {"query": "Python async"},
}

text = json.dumps(payload, ensure_ascii=False)
data = json.loads(text)

print(data["tool"])
```

必须理解：

- `json.dumps(python_obj)`：Python 对象 → JSON 字符串。
- `json.loads(json_text)`：JSON 字符串 → Python 对象。
- `json.dump()` / `json.load()` 面向文件对象；`json.dumps()` / `json.loads()` 面向字符串。
- JSON object 通常对应 Python `dict`；JSON array 对应 `list`。
- JSON 原生类型：object、array、string、number、boolean、null。Python `None` 映射为 JSON `null`；tuple 通常编码为 array，读回后变成 `list`；`set` 默认不能直接序列化。
- 解析不可信输入时捕获 `json.JSONDecodeError`，并校验字段结构。

**English self-check.** What is the difference between `json.dumps` and `json.dump`?

---

## P0｜HTTP APIs: Calling External Services（调用外部模型和工具服务）

**Core idea.** An HTTP client sends a request and receives a response; always consider status codes, timeouts, and network failures.  
HTTP 客户端发送请求（request）并接收响应（response）；始终考虑状态码（status code）、超时（timeout）和网络失败。

常见方法：`GET` 读取资源；`POST` 提交数据或触发操作；`PUT / PATCH` 更新资源；`DELETE` 删除资源。

```python
import httpx

response = httpx.get(
    "https://httpbin.org/get",
    params={"q": "python"},
    timeout=10.0,
)
response.raise_for_status()  # Raise for HTTP 4xx/5xx responses.
payload = response.json()
print(payload)
```

调用 API 要养成习惯：设置超时、检查状态码、处理网络异常、验证响应格式；不要假设请求一定成功或返回内容一定正确。

**English self-check.** Why should every external API call have a timeout?

---

## P0｜async / await: Asynchronous I/O（异步 I/O）

**Core idea.** Asynchronous I/O allows the event loop to run other tasks while the current task is waiting for I/O.  
异步 I/O 允许事件循环（event loop）在当前任务等待 I/O 时运行其他任务。

```python
import asyncio

async def fetch_one(name: str) -> str:
    print(f"start {name}")
    await asyncio.sleep(1)  # Simulate non-blocking I/O.
    return f"done {name}"

async def main():
    results = await asyncio.gather(
        fetch_one("A"),
        fetch_one("B"),
        fetch_one("C"),
    )
    print(results)

if __name__ == "__main__":
    asyncio.run(main())
```

记忆要点：

- `async def` 定义协程函数（coroutine function）；调用它通常得到 coroutine 对象，不代表函数体已完整运行。
- `await` 等待可等待对象（awaitable），并允许事件循环调度其他任务。
- `asyncio.gather()` 可并发等待多个任务；并发不等于 CPU 密集型计算自动加速。
- 异步函数里应尽量使用支持异步的 I/O 客户端；在事件循环中执行长时间阻塞操作会拖慢整个循环。
- 不要在每个函数内部随意调用 `asyncio.run()`；通常在应用入口管理事件循环。

**English self-check.** What does `await` allow the event loop to do?

---

## P0｜Type Hints & Pydantic: Input and Output Schemas（输入输出结构）

**Core idea.** Type hints describe expected types; a validation library checks whether incoming data conforms to a schema.  
类型提示（type hints）描述预期类型；校验库（validation library）检查传入数据是否符合结构定义（schema）。

```python
from pydantic import BaseModel, Field  # Pydantic v2 API

class SearchArgs(BaseModel):
    query: str = Field(min_length=1, max_length=200)
    limit: int = Field(default=5, ge=1, le=20)

args = SearchArgs(query="Python Agent", limit=5)
print(args.model_dump())
```

Agent 工具尤其需要明确 Schema：参数名、类型、必填项、范围和说明。模型生成的参数仍然是不可信输入（untrusted input），执行工具前必须验证。

**English self-check.** Why should tool arguments from an LLM be validated?

---

## P0｜Environment Variables & Secret Management（环境变量与密钥管理）

**Core idea.** Store secrets outside source code and load them from the environment at runtime.  
把密钥（secret）放在源码之外，并在运行时从环境（environment）加载。

```python
import os

api_key = os.environ.get("OPENAI_API_KEY")
if not api_key:
    raise RuntimeError("Missing OPENAI_API_KEY")
```

本地开发常用 `.env` 文件配合 `python-dotenv` 加载；`.env` 应加入 `.gitignore`，仓库中可提供不含真实密钥的 `.env.example`。

**English self-check.** Why must API keys never be committed to Git?

---

## P1｜Logging: Record Application Events（用日志记录程序事件）

**Core idea.** Logs provide a structured record of what an application did and help developers diagnose failures.  
日志（logs）结构化记录程序做了什么，帮助开发者诊断失败。

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
logger = logging.getLogger(__name__)

logger.info("Agent started")
logger.warning("Tool returned no results")

try:
    risky_operation()
except Exception:
    logger.exception("Unexpected failure")  # exc_info is attached only inside except blocks
```

Agent 系统日志至少应帮助定位：请求开始与结束、使用了哪个工具、执行耗时、错误类型、重试次数。不要记录 API Key、隐私信息或完整敏感内容。

**English self-check.** What information should a useful log record contain?

---

## P1｜pytest: Test Functions and Edge Cases（测试函数与边界情况）

**Core idea.** A unit test verifies a small piece of behavior under controlled inputs.  
单元测试（unit test）在受控输入下验证一小块行为。

```python
# test_math_utils.py
from math_utils import add


def test_add():
    assert add(2, 3) == 5


def test_add_negative():
    assert add(-2, 2) == 0
```

```bash
python -m pip install pytest
python -m pytest
```

至少测试：正常输入、空输入、错误类型、边界值、外部服务失败、工具返回无效数据。测试应尽量验证行为，不要只验证内部实现细节。

**English self-check.** What is an edge case? Give one example from your project.

---

## P1｜Context Managers（上下文管理器）

**Core idea.** A context manager sets up a resource and reliably cleans it up when the `with` block exits.  
上下文管理器获取资源，并在 `with` 块退出时可靠清理。

```python
from contextlib import contextmanager

@contextmanager
def managed_resource():
    print("acquire")
    try:
        yield "resource"
    finally:
        print("release")

with managed_resource() as resource:
    print(resource)
```

**English self-check.** What happens in the `finally` part if an exception occurs inside the `with` block?

---

# 高频语法速查表 | Quick Syntax Reference

| 需求 | 写法 |
|---|---|
| 格式化字符串 | `f"Hello, {name}"` |
| 获取长度 | `len(items)` |
| 类型判断 | `isinstance(value, str)` |
| 是否为空 | `if not items:` |
| 是否为 `None` | `if value is None:` |
| 遍历时取索引 | `for i, x in enumerate(items):` |
| 同时遍历两个序列 | `for a, b in zip(xs, ys):` |
| 字典安全读取 | `data.get("key", default)` |
| 列表推导式 | `[f(x) for x in items if condition(x)]` |
| 排序并返回新列表 | `sorted(items, key=..., reverse=True)` |
| 读取 UTF-8 文本 | `Path("a.txt").read_text(encoding="utf-8")` |
| 写入 UTF-8 文本 | `Path("a.txt").write_text(text, encoding="utf-8")` |
| JSON 编码 | `json.dumps(data, ensure_ascii=False)` |
| JSON 解码 | `json.loads(text)` |
| 捕获异常 | `try: ...` / `except ValueError as exc: ...` |
| 创建虚拟环境 | `python -m venv .venv` |
| 安装依赖 | `python -m pip install package_name` |
| 运行测试 | `python -m pytest` |
| 异步入口 | `asyncio.run(main())` |
| 并发等待协程 | `await asyncio.gather(task1(), task2())` |

---

# 最小 Agent 项目的 Python 结构示意

```text
mini_agent/
├── .env.example
├── .gitignore
├── pyproject.toml
├── src/
│   └── mini_agent/
│       ├── __init__.py
│       ├── main.py          # application entry
│       ├── config.py        # env vars and config
│       ├── schemas.py       # Pydantic input/output models
│       ├── agent.py         # Agent main flow
│       ├── llm_client.py    # model API client
│       └── tools/
│           ├── __init__.py
│           └── search.py    # tool implementation
└── tests/
    ├── test_schemas.py
    └── test_tools.py
```

一个 Agent 工具函数的最小形态：

```python
from pydantic import BaseModel, Field

class SearchInput(BaseModel):
    query: str = Field(min_length=1)


def search_tool(raw_arguments: dict) -> dict:
    """Validate arguments, execute search, and return a structured result."""
    args = SearchInput.model_validate(raw_arguments)

    # Replace with a real search service call.
    results = [{"title": "Example", "url": "https://example.com"}]

    return {
        "ok": True,
        "query": args.query,
        "results": results,
    }
```

必须形成的安全意识：**模型可以提出工具调用，但不应该因此自动获得任意执行权限。** 工具应有明确参数 Schema、权限边界、超时、错误处理和可审计结果。不要使用 `eval()` 或 `exec()` 执行模型生成的任意 Python 代码。

---

# 最后复习：知识掌握检查表 | Mastery Checklist

## Python Core（Python 核心）

- [ ] 我能解释变量、对象、常见数据类型，以及可变 / 不可变对象区别。
- [ ] 我能熟练写条件分支、`for`、`while`、`break`、`continue`。
- [ ] 我知道何时使用 `list`、`tuple`、`dict`、`set`。
- [ ] 我能处理字符串、切片、格式化和输入转换。
- [ ] 我能定义函数，使用默认参数、关键字参数、`*args`、`**kwargs`。
- [ ] 我能解释 `return` 和 `print` 的区别。
- [ ] 我能使用模块、包和 `if __name__ == "__main__"`。
- [ ] 我能用 `pathlib`、`with open()` 读写文件。
- [ ] 我能使用 `json` 保存和加载结构化数据。
- [ ] 我能使用 `try / except` 处理预期错误。
- [ ] 我理解推导式、迭代器和生成器的基本区别。
- [ ] 我能写简单类，并理解继承与组合的区别。
- [ ] 我能创建虚拟环境、安装依赖并运行项目。
- [ ] 我能读懂简单 Pandas DataFrame 操作和 Matplotlib 图表代码。

## AI Agent Development Basics（AI Agent 开发基础）

- [ ] 我能解释 HTTP 请求、响应、状态码、超时和异常。
- [ ] 我能调用一个 HTTP API，并解析 JSON 响应。
- [ ] 我理解 `async`、`await`、协程和 `asyncio.gather()` 的用途。
- [ ] 我能用类型提示表达函数输入输出。
- [ ] 我能用 Pydantic 验证工具输入参数。
- [ ] 我会通过环境变量读取 API Key，不把密钥写进代码仓库。
- [ ] 我会用 `logging` 记录关键执行过程。
- [ ] 我能为工具函数写 pytest 测试。
- [ ] 我知道模型输出和工具参数都需要验证，不能盲目信任。

## Independent Project Test（独立项目测试）

- [ ] 我能独立完成一个带 JSON 持久化的命令行小应用。
- [ ] 我能把程序拆成多个模块，且导入模块不会触发意外副作用。
- [ ] 我能写一个通过 HTTP 调用外部 API 的异步函数。
- [ ] 我能写一个经过参数校验、具有错误处理的简单 Agent Tool。
