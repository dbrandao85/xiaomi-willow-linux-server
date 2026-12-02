# Plano de ação — Willow (Nura) como servidor Linux

## Objetivo

Transformar o **Xiaomi Redmi Note 8T (xiaomi-willow, SM6125)** rodando **Nura** em um servidor Linux headless, sem transcode, com:

- **Armazenamento**: HD externo via USB OTG (hub USB-C com PD pass-through).
- **Serviços**: `qbittorrent-nox`, `Samba`, `Jellyfin`.
- **Rede**: Wi‑Fi (caminho QA2 já validado) ou Ethernet USB (preferível se disponível).

## Fora de escopo (por enquanto)

- Uso como smartphone: modem/chamadas/SMS/dados móveis, câmera, GPS, áudio de chamada, Bluetooth, sensores.
- Transcoding de vídeo no Jellyfin (CPU/VPU). **Política**: Direct Play/Direct Stream.
- Estabilizar todos os itens “Broken” da wiki Nura; apenas os necessários ao servidor.

## Baseline conhecido

| Item | Estado |
|---|---|
| Nura wiki willow | Flashing/USB Networking/USB OTG = Works; Screen = Partial; demais = Broken/Untested |
| Device package Nura | `device-xiaomi-willow`, depende de `linux-nura-qcom-sm61x5`, DTB `qcom/sm6125-xiaomi-willow`, fastboot/append_dtb |
| Wi‑Fi (teste temporário nosso) | 2,4 GHz OK; 5 GHz instável em sinal fraco com HT/VHT, estável em 802.11a legado. Requer patches QA2 + `rmtfs`/`tqftpserv`/BDF/QRTR/modem. |
| Transcode | Não usar. Jellyfin em modo Direct Play. |

Evidência local: `D:\REA\work\willow-wifi-handoff.md`.

## Pré-requisitos de hardware

- [ ] Hub USB-C com **PD pass-through** (carrega o celular e fornece OTG ao mesmo tempo).
- [ ] Fonte USB-C adequada na entrada PD do hub.
- [ ] HD/SSD externo (preferir SSD ou HD 2,5" com alimentação pelo hub; evitar HD que peça mais corrente que o hub entrega).
- [ ] Cabo USB-C de dados confiável.
- [ ] Rede: roteador com DHCP reserva, ou cabo Ethernet + adaptador USB Ethernet (se optar por rede cabeada).
- [ ] Acesso ao PC para `fastboot`, SSH e logs.

## Critérios de pronto (MVP)

- [ ] Nura instala/boota de forma persistente no willow.
- [ ] Acesso SSH estável pela rede (IP reservado).
- [ ] HD externo monta automaticamente por UUID após reboot.
- [ ] qBittorrent WebUI acessível na LAN e baixando no HD.
- [ ] Samba acessível na LAN com usuário dedicado e share no HD.
- [ ] Jellyfin acessível na LAN, biblioteca indexada, Direct Play funcionando em cliente compatível.
- [ ] Após reboot: rede, HD e os 3 serviços voltam sem intervenção manual.
- [ ] Sem transcode habilitado por padrão.

---

## Fase 0 — Decisões e inventário (30 min)

**Objetivo**: fechar variáveis antes de mexer no sistema.

- [ ] Confirmar variante: RAM (3/4 GB) e armazenamento interno.
- [ ] Confirmar rede: **A) Ethernet USB** ou **B) Wi‑Fi**. Recomendação: Ethernet para servidor; Wi‑Fi se não houver adaptador.
- [ ] Confirmar HD: tamanho, tipo, filesystem desejado (**ext4** recomendado).
- [ ] Definir nomes/endereços: hostname, IP reservado, usuário admin, nomes de shares.
- [ ] Definir política de mídia: apenas Direct Play; formatos-alvo H.264 8-bit + AAC em MP4 quando possível.

**Saída**: ficha de inventário preenchida.

## Fase 1 — Teste físico OTG + energia (bloqueador)

**Objetivo**: provar que o hardware aguenta o modo servidor.

1. Conectar: fonte PD -> hub PD pass-through -> celular USB-C; HD no hub.
2. No celular (Nura/boot atual), verificar:
   ```sh
   lsusb
   dmesg | tail -n 80
   lsblk -f
   cat /sys/class/power_supply/*/status 2>/dev/null
   cat /sys/class/power_supply/*/online 2>/dev/null
   ```
3. Confirmar que o HD aparece como bloco (`/dev/sdX` ou similar) e que o aparelho não entra em ciclo de desconexão.
4. Se usar adaptador Ethernet USB, confirmar `ip link` mostra interface nova.

**Go/No-Go**: se o HD não estabiliza com alimentação, **não avançar** até trocar hub/fonte/HD. Este é o bloqueador físico principal.

## Fase 2 — Instalação persistente do Nura

**Objetivo**: sair do boot temporário/NBD e ter sistema persistente.

1. Seguir instalação do Nura para willow (wiki do Nura). Fazer backup do que for necessário antes.
2. Após instalar, validar boot, login e rede básica.
3. Coletar baseline:
   ```sh
   uname -a
   cat /etc/os-release
   cat /proc/device-tree/compatible
   lsmod | grep -E 'ath10k|venus|uvc|uas|usb_storage'
   ip a
   df -h
   free -h
   ```
4. Atualizar pacotes conforme política do Nura/pmOS.

**Go/No-Go**: boot persistente + shell/SSH local funcional.

## Fase 3 — Rede e acesso remoto

**Objetivo**: servidor acessível sem depender de tela.

### 3A — Ethernet USB (preferida)
- [ ] Conectar adaptador, obter DHCP.
- [ ] Reservar IP no roteador.
- [ ] Validar após reboot.

### 3B — Wi‑Fi (se necessário)
- [ ] Confirmar se kernel Nura já inclui patches equivalentes ao QA2; se não, portar patches para `linux-nura-qcom-sm61x5`.
- [ ] Garantir serviços: QRTR/rmtfs/tqftpserv/pd-mapper/modem conforme imagem.
- [ ] Garantir BDF correto: testar `bdwlan.bin` genérico; não assumir `bdf_c3j.bin`.
- [ ] Configurar wpa_supplicant/NetworkManager. Se 5 GHz instável, fixar 2,4 GHz ou perfil legado.
- [ ] Validar: `ping gateway`, `ping 1.1.1.1`, resolução DNS.

### SSH
- [ ] Instalar/habilitar SSH.
- [ ] Autenticação por chave; desabilitar senha se possível.
- [ ] Testar acesso a partir do PC.
- [ ] Confirmar SSH sobe no boot antes de depender do modo headless.

**Go/No-Go**: SSH estável após reboot.

## Fase 4 — Armazenamento externo

**Objetivo**: HD montado de forma confiável.

1. Identificar disco e partição:
   ```sh
   lsblk -f
   blkid
   ```
2. Formatar como ext4 (destrói dados do HD — confirmar antes):
   ```sh
   mkfs.ext4 -L willow-data /dev/sdX1
   ```
3. Criar ponto de montagem e `/etc/fstab` por UUID:
   ```
   UUID=<uuid> /srv/data ext4 defaults,nofail,x-systemd.device-timeout=30,noatime 0 2
   ```
4. Criar estrutura:
   ```sh
   mkdir -p /srv/data/{torrents,media,samba,jellyfin,swap}
   chown -R root:root /srv/data
   ```
5. Swapfile no HD (ex.: 2G, ajustar para RAM):
   ```sh
   dd if=/dev/zero of=/srv/data/swap/swapfile bs=1M count=2048
   chmod 600 /srv/data/swap/swapfile
   mkswap /srv/data/swap/swapfile
   swapon /srv/data/swap/swapfile
   ```
   Adicionar ao fstab com `nofail`.
6. Testar reboot e remontagem.

**Go/No-Go**: após reboot, `/srv/data` montado e swap ativo.

## Fase 5 — Serviços

### 5.1 qBittorrent-nox
- [ ] Instalar pacote (`qbittorrent-nox` ou equivalente na distro).
- [ ] Criar usuário de serviço dedicado (ex.: `qbt`).
- [ ] Diretório de downloads: `/srv/data/torrents`.
- [ ] Habilitar WebUI, porta LAN, senha forte.
- [ ] Configurar serviço para iniciar no boot.
- [ ] Validar: login na WebUI, download de teste legal, arquivo aparece no HD.

### 5.2 Samba
- [ ] Instalar Samba.
- [ ] Criar usuário Samba dedicado.
- [ ] Share inicial:
  - `[media]` -> `/srv/data/media`, leitura/escrita conforme necessidade.
  - `[torrents]` -> `/srv/data/torrents`, opcional.
- [ ] Restringir a LAN (`hosts allow`/firewall).
- [ ] Habilitar serviço no boot.
- [ ] Validar: acesso pelo Windows (`\\<ip>\media`), criar/ler/apagar arquivo de teste.

### 5.3 Jellyfin
- [ ] Instalar Jellyfin (pacote/repositório compatível com aarch64/Nura/Alpine).
- [ ] Usuário de serviço com acesso de leitura a `/srv/data/media` (e escrita só onde necessário).
- [ ] Desabilitar/evitar transcoding:
  - Em Dashboard > Playback/Transcoding, não habilitar HW accel inexistente.
  - Preferir clientes com Direct Play.
- [ ] Adicionar biblioteca apontando para `/srv/data/media`.
- [ ] Habilitar serviço no boot.
- [ ] Validar: abrir WebUI, indexar, reproduzir arquivo compatível em Direct Play.

**Go/No-Go**: os 3 serviços respondem na LAN e sobrevivem a reboot.

## Fase 6 — Endurecimento e operação

- [ ] **Firewall**: permitir apenas SSH, WebUI qBittorrent, Samba, Jellyfin na LAN.
- [ ] **Atualizações**: definir rotina; não atualizar kernel sem testar Wi‑Fi QA2.
- [ ] **Backup de config**: exportar configs de qBittorrent, Samba, Jellyfin; copiar para fora do aparelho.
- [ ] **Monitoramento**: `htop`, `df -h`, `free -h`, temperatura (`/sys/class/thermal/*/temp`), `journalctl -p err`.
- [ ] **Watchdog de montagem**: garantir que serviços falhem claramente se `/srv/data` não montar (systemd unit deps ou checagem no script).
- [ ] **Energia**: testar queda/retorno de energia; documentar comportamento. Considerar UPS se os dados importarem.
- [ ] **Registro**: anotar versões de kernel, pacotes, patches QA2, UUID do HD, IP.

## Riscos e mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| OTG + carga no mesmo USB-C | servidor não carrega | hub PD pass-through alimentado; validar antes |
| Wi‑Fi stock Broken no Nura | sem rede | Ethernet USB ou portar QA2 |
| Battery Broken na wiki | desligamento/instabilidade | alimentação externa estável; avaliar operação sem bateria só se seguro |
| HD desliga por energia | corrupção/downtime | hub alimentado, ext4, `nofail`, backups |
| 3/4 GB RAM | OOM/Jellyfin pesado | sem transcode, swap no HD, limitar Jellyfin |
| Atualização quebra Wi‑Fi QA2 | perda de acesso remoto | Ethernet de fallback, backup de kernel/módulo, changelog |
| Calor em operação contínua | throttling/desligamento | ventilação, monitorar temperatura |

## Ordem de execução recomendada

1. Fase 0 e Fase 1 — **não pular** (bloqueadores físicos).
2. Fase 2 e Fase 3 — base acessível.
3. Fase 4 — storage confiável.
4. Fase 5 — um serviço por vez, validando reboot.
5. Fase 6 — só após MVP estável.

## Próxima ação imediata

Começar pela **Fase 0/1**: confirme se você tem hub USB-C com PD pass-through e, se possível, cole a saída de `lsusb`, `lsblk -f` e `dmesg | tail -n 60` com o HD conectado (no ambiente atual ou no Nura).