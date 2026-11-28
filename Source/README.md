# Griductive Solver

Griductive Solver là trò chơi suy luận logic viết bằng Python và Tkinter. Trò
chơi dùng CNF và thuật toán DPLL để cung cấp gợi ý và giải các màn chơi.

## Yêu cầu

- Python 3.10 trở lên.
- Tkinter. Trên Windows, Tkinter thường được cài cùng Python; trên Ubuntu có
  thể cần cài thêm `python3-tk`.
- Các thư viện trong `requirements.txt`.

## Cài đặt và chạy

Mở terminal tại thư mục `Source`, nơi chứa `main.py` và `requirements.txt`.

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python main.py
```

### Linux hoặc macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Để mở một màn chơi cụ thể:

```bash
python main.py --puzzle puzzles/level_4x4_hard.json
```

## Kiểm thử

Chạy từ thư mục `Source`:

```bash
python -m unittest discover -s tests -v
```

## Chạy thí nghiệm

Trình chạy thí nghiệm dùng `SIGALRM` để giới hạn thời gian, nên cần chạy trên
Linux hoặc Ubuntu trong WSL. Từ thư mục `Source`:

```bash
python -m experiments.run_experiments
python -m experiments.plot_results
```

Kết quả được lưu trong `experiments/results/`.
