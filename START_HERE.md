# Team 2 D2 Commands

This page covers the commands to run our Network Monitoring and Alert System, repeat the comparison, and inspect the saved results. Run the commands from the folder that contains `run_demo.py` and `benchmark.py`.

## Setup

We ran the project on Ubuntu 26.04.1 LTS. Use an Ubuntu machine or VM with sudo access. Install the dependencies if needed.

```bash
sudo apt update
sudo apt install python3 mininet openvswitch-switch python3-os-ken
sudo systemctl start openvswitch-switch
```

Run one experiment at a time. The launcher uses Mininet switches `s1` and `s2` and a controller on `127.0.0.1:6653`. Exit any earlier project run using these resources before starting another.

## Run the tests and demo

```bash
python3 -m unittest discover -s tests -v
sudo python3 run_demo.py --mode adaptive
```

The adaptive demo takes about 90 seconds. It checks host connectivity, high-utilization alerts and recovery, and whether the monitor detects the `h2` sender stopping and restarting. The terminal shows the polling interval and the final `PASS` or `NOT OBSERVED` checks.

To run the same demo with fixed polling, use the following command.

```bash
sudo python3 run_demo.py --mode fixed
```

Each demo prints its output directory after `Evidence:`. Open `summary.json` there for the check results and `polling.jsonl` for switch requests and interval changes. When the demo records alert events, they appear in `alerts.jsonl`.

## Repeat the comparison

```bash
sudo python3 benchmark.py --pairs 3
```

This runs three fixed and three adaptive trials with the same topology, traffic phases, and alert rules. It takes about 9–10 minutes. The command prints the location of `comparison.md`. That folder also contains `trials.csv` and the logs for each trial.

## Inspect the submitted results

The repository includes the evidence from our six-trial benchmark.

- [Results and findings](D2_RESULTS.md)
- [Fixed and adaptive comparison](evidence/comparison-20261114-112425-010628/comparison.md)
- [Individual trial results](evidence/comparison-20261114-112425-010628/trials.csv)
- [Example adaptive demo output](evidence/comparison-20261114-112425-010628/pair-2-adaptive/terminal.log)
