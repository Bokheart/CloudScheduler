# CloudScheduler

CloudScheduler is a classroom simulator for comparing single-CPU process scheduling policies. It computes completion time, turnaround time, waiting time, and simulated CPU utilization. These metrics describe the simulated workload, not the computer hosting the app.

The Python engine implements First-Come, First-Served (FCFS), Shortest Job First (SJF), Shortest Remaining Time First (SRTF), Round Robin (RR), and non-preemptive priority scheduling.

## Quick start

Install Python 3.10 or newer and Git. Clone the repository and create a virtual environment:

```sh
git clone https://github.com/Bokheart/CloudScheduler.git
cd CloudScheduler
python -m venv .venv
```

Activate it with `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS/Linux. On Windows, you can use `py -3` to create the environment if `python` is not on your PATH.

```sh
python -m pip install -r requirements.txt
python -c "from app_multi import app, init_db; init_db(); app.run(host='127.0.0.1', port=5001)"
```

1. Open [http://127.0.0.1:5001/records](http://127.0.0.1:5001/records). The bundled SQLite database may already contain example results.
2. Click **Generate 50 Experiments for Current Algorithm (and Switch to Next)**. The app stores the batch in `results.db` and advances to the next algorithm.
3. Stop the server with **Ctrl+C**. If port 5001 is in use, choose another port in both the startup command and the URL.

No Node.js build is required for these steps. This is a local teaching demo; do not expose the development server to the public Internet.

## Compare two algorithms on identical inputs

The batch generator uses new random inputs, so separate batches are not an apples-to-apples comparison. Use the Python engine to compare the same tasks:

```sh
python -c "from copy import deepcopy; from scheduler import fcfs, sjf; tasks = [{'id': 1, 'arrival': 0, 'burst': 4}, {'id': 2, 'arrival': 0, 'burst': 2}]; print('FCFS average wait:', fcfs(deepcopy(tasks))['avg_wt']); print('SJF average wait:', sjf(deepcopy(tasks))['avg_wt'])"
```

Expected average waiting times: FCFS **2.0**, SJF **1.0**. Each algorithm gets its own copy because it adds results to the task dictionaries.

## Repository notes

- `scheduler.py` contains the simulation and metrics. `app_multi.py` serves the Flask app and writes experiment results to SQLite.
- `build/` contains compiled React assets served at `/`. The current Flask entry point does not implement `POST /simulate`. Use `/records` or the Python example above rather than the custom-input UI or `test_request_multi.py`.
- Some algorithm timelines summarize a task's start and finish instead of logging every preemption or time slice.

## License

Project code is distributed under the [MIT License](LICENSE). Third-party components retain their own licenses.
