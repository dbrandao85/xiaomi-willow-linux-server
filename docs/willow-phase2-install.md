# Fase 2 — Instalação persistente do Nura no willow

> **Status**: runbook preparado. **NÃO execute comandos de flash sem confirmar os gates.**  
> Dispositivo: Xiaomi Redmi Note 8T (`xiaomi-willow`, SM6125).  
> Objetivo: sair do boot temporário e ter Nura persistente, para depois usar Wi‑Fi/SSH sem USB e ligar HD via OTG.

## 0) Gates obrigatórios (responder antes de avançar)

| Gate | Pergunta | Status |
|---|---|---|
| G1 | Bootloader desbloqueado? | PENDENTE |
| G2 | Backup completo feito (TWRP/todas as partições)? | PENDENTE |
| G3 | Pode sobrescrever/alterar partições Android (kernel/rootfs/vbmeta/dtbo)? Ou quer dual boot? | PENDENTE |
| G4 | Variante do willow: 3/4 GB RAM? 32/64/128 GB? | PENDENTE |
| G5 | Você aceita que `flash_kernel`, `flash_rootfs`, `flash_vbmeta` e `fastboot erase dtbo` são destrutivos? | PENDENTE |

**Regra:** só passar do Gate 5 após confirmação explícita do usuário em cada bloco destrutivo.

## 1) Estado do PC (verificado)

- Windows, fastboot/adb: `D:\platform-tools\fastboot.exe` (37.0.1), `adb.exe`.
- WSL2 Ubuntu: `Running`, Python 3.14.4, git 2.53.0.
- pmbootstrap: a instalar/verificar no WSL.

## 2) Preparar ambiente no PC (não destrutivo)

### 2.1 Instalar pmbootstrap (WSL Ubuntu)

```bash
wsl.exe -d Ubuntu -e bash -lc "python3 -m pip install --user pmbootstrap"
wsl.exe -d Ubuntu -e bash -lc "~/.local/bin/pmbootstrap --version"
```

Se o PATH não incluir `~/.local/bin`, usar o caminho completo.

### 2.2 Obter pmaports do Nura

Nura usa pmaports próprio: `https://gitlab.nura.eco/nura/pmaports`.

Opção A — deixar `pmbootstrap init` clonar (se suportar URL customizada na sua versão).  
Opção B — clonar manualmente:

```bash
wsl.exe -d Ubuntu -e bash -lc "mkdir -p ~/nura && cd ~/nura && git clone https://gitlab.nura.eco/nura/pmaports.git"
```

> Observação: `gitlab.nura.eco` pode ter proteção Anubis em browser; `git clone` HTTPS normalmente funciona, mas confirme.

### 2.3 Habilitar USB/fastboot no WSL (se necessário)

No Windows, fastboot já existe em `D:\platform-tools`. Pode-se flashear pelo Windows (mais simples) ou encaminhar USB ao WSL via `usbipd-win`. **Preferir fastboot no Windows** para evitar dor com usbipd.

## 3) Backup (obrigatório, antes de flash)

A wiki Nura recomenda: instalar TWRP e fazer backup de **todas** as partições.

Checklist mínimo:
- [ ] Backup de boot, dtbo, vbmeta, super/system/vendor/product (conforme layout), userdata, modem/efs se aplicável.
- [ ] Cópia do backup fora do celular.
- [ ] Anotar estado atual: versão Android, slot ativo, bootloader status.

Comando útil (somente leitura):

```powershell
D:\platform-tools\fastboot.exe getvar all
```

## 4) pmbootstrap init/install (não grava no celular até flasher)

Executar no WSL:

```bash
~/.local/bin/pmbootstrap init
```

Respostas esperadas (confirmar conforme Nura):
- Channel/edge conforme Nura (verificar docs Nura; pode exigir `pmaports` local do Nura).
- Vendor: `xiaomi`
- Device: `willow`
- Username: `<seu_usuario>`
- UI: `none` ou `console` para servidor (evita peso de Phosh/Plasma no 3/4 GB).
- Extra packages: openssh, etc. (podemos ajustar depois).

Depois:

```bash
~/.local/bin/pmbootstrap install
```

Isso gera imagens no workdir do pmbootstrap, **não flashea** ainda.

## 5) Flash (DESTRUTIVO — confirmar gate G5)

> **PARE AQUI até o usuário confirmar G1-G5.**  
> Conecte o celular em modo fastboot. Verifique:

```powershell
D:\platform-tools\fastboot.exe devices
D:\platform-tools\fastboot.exe getvar unlocked
D:\platform-tools\fastboot.exe getvar current-slot
```

Se tudo confirmado, os comandos padrão da wiki Nura são:

```bash
pmbootstrap flasher flash_kernel
pmbootstrap flasher flash_rootfs
pmbootstrap flasher flash_vbmeta
```

E no Windows/fastboot:

```powershell
D:\platform-tools\fastboot.exe erase dtbo
D:\platform-tools\fastboot.exe reboot
```

**Atenção:** o caminho exato pode variar com Nura/pmbootstrap/device package. Antes de executar, inspecionar `pmbootstrap flasher --help` e a saída de `pmbootstrap flasher flash_kernel --dry-run` se disponível.

## 6) Pós-instalação (primeiro boot)

1. Conectar display/teclado ou rede USB/serial conforme disponível.
2. Obter IP, habilitar SSH.
3. Confirmar boot:

```sh
uname -a
cat /etc/os-release
ip a
df -h
free -h
```

4. Configurar SSH por chave, desabilitar login por senha.
5. Voltar ao `willow-server-plan.md` Fase 3.

## 7) Riscos específicos

- Perda de Android/dados se backup incompleto.
- `erase dtbo` pode afetar boot; o device package Nura define o fluxo esperado.
- Wi‑Fi pode ficar Broken no kernel stock Nura; teremos que portar QA2.
- USB OTG e carregamento simultâneo exigem hub PD pass-through.
- Se algo der errado, recuperação via fastboot/TWRP depende do backup.

## 8) Próximas ações que eu posso fazer agora (sem tocar no celular)

- [ ] Instalar `pmbootstrap` no WSL.
- [ ] Clonar `https://gitlab.nura.eco/nura/pmaports` no WSL.
- [ ] Inspecionar device package willow no pmaports clonado.
- [ ] Gerar um checklist de backup específico.
- [ ] Preparar configuração `pmbootstrap init` não interativa depois que você responder G1-G4.

## 9) Informações que preciso do usuário

Responda:

1. G1: bootloader desbloqueado?  
2. G2: backup completo já feito? onde?  
3. G3: pode substituir Android / instalar Nura dedicado, ou precisa dual boot?  
4. G4: RAM/armazenamento do seu willow?  
5. O celular está conectado ao PC agora? (`fastboot devices` consegue ver quando em fastboot?)