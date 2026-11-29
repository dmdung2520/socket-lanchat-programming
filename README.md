# LAN Chat & File Sharing

## 1. Project Structure

```text
socket-lanchat-programming/
│
├── docs/
│   ├── report/
│   └── wireshark/
│
├── downloads/
│
├── src/
│   ├── chat.py
│   ├── discovery.py
│   ├── filetransfer.py
│   ├── lanchat.py
│   ├── protocol.py
│   └── ui.py
│
├── tests/
│   ├── test_filetransfer.py
│   ├── test_chat.py
│   ├── test_integration.py
│   └── test_protocol.py
│
├── .gitignore
├── pytest.ini
├── requirements.txt
└── README.md
```

### Main directories and files

| Directory / File | Description |
|---|---|
| `src/` | Contains the main application source code |
| `tests/` | Contains automated tests for the application |
| `docs/` | Stores project reports and Wireshark materials |
| `downloads/` | Stores files received from other users during file transfers |
| `requirements.txt` | Lists Python dependencies |
| `pytest.ini` | Contains pytest configuration |
| `.gitignore` | Specifies files and directories Git should ignore |
| `README.md` | Provides project installation, usage, and testing instructions |

### Main source files

| File | Responsibility |
|---|---|
| `lanchat.py` | Application entry point and command processing |
| `discovery.py` | UDP peer discovery and online status |
| `chat.py` | TCP connections and chat communication |
| `protocol.py` | Message framing and protocol handling |
| `filetransfer.py` | File sending and receiving |
| `ui.py` | Console user interface |


## 2. Installation

### Requirements

- Python 3.10 or later
- pip

### Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
```

**Linux / macOS:**

```bash
python3 -m venv .venv
```

### Activate the virtual environment

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```cmd
.venv\Scripts\activate.bat
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

After activation, `(.venv)` should appear at the beginning of your terminal prompt.

### Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Deactivate the virtual environment

When you finish working, run:

```bash
deactivate
```

## 3. Usage

### Windows Firewall Configuration

To allow LAN Chat to communicate with other devices on the local network, run PowerShell as Administrator and execute:

```powershell
New-NetFirewallRule -DisplayName "Allow Python LAN Chat" -Direction Inbound -Program (Get-Command python).Source -Action Allow -Profile Private
```

### Start the application

Open a terminal and run:

```bash
python src/lanchat.py --name Quan --port 5000 --bcast 127.255.255.255
```

Open another terminal and run:

```bash
python src/lanchat.py --name Minh --port 5001 --bcast 127.255.255.255
```
You can replace `Quan` and `Minh` with any names you prefer.

The two instances can now discover each other and communicate.

> For testing on the same computer, use the loopback broadcast address. For communication between computers on the same LAN, replace `127.255.255.255` with the appropriate broadcast address of your network.

### Available commands

| Command | Description |
|---|---|
| `/list` | Display discovered peers |
| `/chat <name\|number>` | Select a peer to chat with |
| `/leave` | Leave the current chat |
| `/send <file>` | Send a file to the selected peer |
| `/status online` | Set status to online |
| `/status away` | Set status to away |
| `/help` | Display available commands |
| `/quit` | Exit the application |

## 4. Testing

Run all tests from the project root directory:

Run all tests using pytest:

```bash
python -m pytest -v
```

Run all tests using unittest: 

```bash
python -m unittest discover -s tests -v
```

### Run individual test files

```bash
python -m unittest tests.test_chat -v
python -m unittest tests.test_filetransfer -v
python -m unittest tests.test_integration -v
```


### Wireshark testing

Use Wireshark to capture and inspect network traffic.

**UDP discovery filter:**

```text
udp.port == 9999
```

**TCP communication filter:**

```text
tcp.port == 5000 || tcp.port == 5001
```

Verify that:
- UDP discovery packets are exchanged between peers.
- TCP connections are established for chat communication.
- Chat messages are transmitted successfully.
- File data is transferred between peers.