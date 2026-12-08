# cyrus-ai
Cyrus is an experimental memory-based sequence prediction engine — a lightweight alternative to LLMs.

## Usage
Requires PHP 8+.

```bash
git clone https://github.com/i-tabu/cyrus-ai.git
cd cyrus-ai
php cyrus.php
```
Trains from `corpus.txt`, saves JSON files in `layers/`, and opens a prompt. Retrains on each run.

## SSDB version
Start an SSDB server, then copy and edit its connection settings:

```bash
cp config.json.sample config.json
# Edit config.json with your SSDB host, port, and optional password.
php train.php corpus.txt --trust=10
php chat.php
```
Training stores sequences up to 100 characters. `--trust` controls the score added per occurrence (default: 10); repeated training adds to existing scores. Type `exit` to quit either prompt.
