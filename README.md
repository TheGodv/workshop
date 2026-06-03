# MarketLab

MarketLab is a fake-money prediction market app for the Cursor workshop.

## Setup

Clone this repo, open it in Cursor, and ask Cursor to set up the project using
this README.

Run the setup command for your operating system from Cursor's terminal.

### macOS / Linux

```bash
bash ./scripts/unix-setup.sh
```

### Windows

```powershell
pwsh -ExecutionPolicy Bypass -File .\scripts\windows-setup.ps1
```

If `pwsh` is not available, run the same script with Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\windows-setup.ps1
```

The setup script installs the pinned tools, installs dependencies, creates
`.env.local`, and installs the pre-commit hook.

After setup finishes, open a new Cursor terminal. If the workshop provides
Supabase values, add them to `.env.local`.

## Run

```bash
task dev
```

Open [http://localhost:3000](http://localhost:3000).
