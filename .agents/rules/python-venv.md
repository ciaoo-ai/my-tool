---
trigger: always_on
---

# Python 虛擬環境規範 (Use Project venv)

在此專案中執行任何 Python 或套件管理相關指令（如 `python`、`pip` 等）時，一律使用專案根目錄下的 `venv` 虛擬環境，禁止直接使用系統全域的 Python：

- **Windows**: 使用 `.\venv\Scripts\python.exe` 與 `.\venv\Scripts\pip.exe`
- **macOS / Linux**: 使用 `./venv/bin/python` 與 `./venv/bin/pip`
