# stage0-review
阶段0的自己复盘

## 环境要求
Python 3.10+、Git、Git Bash

## 如何运行
```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
python main.py
```
> 这些命令适用于 Windows 的 Git Bash；macOS 或 Linux 的激活命令是 `source .venv/bin/activate`。

## 项目结构
- main.py:可运行的python文件，用来复习函数和随机数
- requirements.txt:记录本目录虚拟环境所引入的依赖

## 我学到了什么
- python -c "import sys; print(sys.executable)"：确认解释器路径在.venv
- git switch -c docs/improve-readme:这是“新建并切换到一个分支”的命令

## 问题记录

- `ModuleNotFoundError: No module named 'numpy'` → 确认提示符有 `(.venv)` 后执行 `python -m pip install -r requirements.txt`
- `NameError: name 'resultt' is not defined. Did you mean: 'result'?` → 变量名拼写错误，改回 `result`
- Git Bash 里 `which python` 路径显示异常 → 用 `python -c "import sys; print(sys.executable)"` 确认真实解释器
