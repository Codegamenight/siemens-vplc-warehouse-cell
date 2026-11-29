# Siemens-style Virtual PLC Warehouse Cell

Independent Python simulation by Victor Olaye demonstrating cyclic PLC scanning and conveyor-cell control concepts. This is not Siemens PLC firmware or a validated industrial control program.

## Design focus

- Modular conveyor cells and simulated sensors
- Timer and latch logic (TON and SR)
- Jam detection and fault signalling
- Mock PLC memory and I/O mapping

## Local exploration

```bash
git clone https://github.com/Codegamenight/siemens-vplc-warehouse-cell.git
cd siemens-vplc-warehouse-cell
python -m venv .venv
```

Review [source files](src/) and the imports in the documented entry point, `src/main.py`, before running. Inspect simulated motor and fault states during execution. Dependencies and execution behaviour require local verification.

Do not connect this demonstration to live machinery or use it as safety logic.

[Professional website](https://victorolaye.com)
