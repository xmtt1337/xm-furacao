# XM Furacão

Dançarina pixel art que vive em cima da barra de tarefas do Windows: magra, cabelo laranja até os
ombros, regata vermelha e calça largona azul com listras brancas que balança atrasada quando ela
dança de um lado pro outro. Faz passinho, chacoalha a calça, braços pro alto, desce e sobe, giro,
polichinelo, acena pro cursor, cansa e senta na beirada da tela. Solta lá de cima, a calça enche de
ar e ela desce de paraquedas.
Um arquivo só (`furacao.exe`), sem GIF nem pasta junto. Windows 10/11 64 bits.

## Instalar (PowerShell)

```powershell
$ProgressPreference='SilentlyContinue'; $d="$env:LOCALAPPDATA\XM Furacao"; Stop-Process -Name furacao -ErrorAction SilentlyContinue; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest "https://github.com/xmtt1337/xm-furacao/releases/latest/download/furacao.exe" -OutFile "$d\furacao.exe"; Start-Process "$d\furacao.exe"
```

Rodar de novo o mesmo comando atualiza para a versão mais recente.

## Usar

- Clique: ela reage. Arrastar: segura ela (dá pra arremessar; ela desce de paraquedas).
- Clique direito nela ou no ícone perto do relógio: todas as danças, tamanho, atravessar cliques,
  iniciar com o Windows e sair.
