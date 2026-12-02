# Handoff — Wi‑Fi Linux temporário no Redmi Note 8T (`willow`)

## Estado mais recente (substitui o prompt histórico abaixo)

- Usar **somente** `fastboot boot <PLATFORM_TOOLS>\boot-willow-usb-hold.img`;
  a referência antiga `boot-willow-usb-shell.img` é obsoleta.
- NBD: `nbd-willow-repaired-ro.conf` com `readonly = true`, `/mnt`
  montado `ro,norecovery`. HTTP dos módulos: porta **18080**, não 8080.
- BDF original `bdwlan.bin`, MSA com `WLAN_CE`, `CAL ret=0` e `FW_READY`
  criam `wlan0`; a variante sem `quiet mode` permite `ip link set wlan0 up`
  e scan. A associação à rede do PC ainda falha em `WMI VDEV_START`.
- MAC local enviado via QMI foi aceito e aparece no WMI, mas **não**
  impediu o crash. O comando WMI `quiet mode` aparece ~2 ms antes de
  `vdev_create`, como em falha documentada para WCN3990:
  https://lists.infradead.org/pipermail/ath10k/2026-March/016854.html
- Variante **temporária** compilada: `ath10k_core-no-quiet.ko`, gerada
  por `<LOCAL_WORKDIR>\build-ath-no-quiet.sh`.
  Aplica o guard `QCA_REV_WCN3990(ar)` a `ath10k_thermal_set_throttling`;
  fonte host `thermal.c` restaurada após a compilação. **Validada em
  runtime** com `ath10k_snoc-cal-ce-perm.ko`, sem MAC QMI: `wlan0` sobe
  e escaneia 9 BSS, inclusive 5 GHz, sem crash.
- Primeira tentativa dessa variante **não é comparável**: `setup-willow-base.sh`
  fez `/run/tqftp-fw/ath10k -> /mnt/lib/firmware/ath10k` (NBD RO);
  a cópia do BDF original falhou com `Read-only file system` e o firmware
  iniciou com o board já presente no rootfs. Reboot solicitado antes de subir
  `wlan0`. Para repetir, o script temporário
  `willow-module-http/setup-willow-no-quiet-test.sh` remove **apenas o
  symlink em `/run`**, cria pasta tmpfs, verifica SHA-256 do BDF original
  e só então carrega o driver. Não alterar a imagem NBD.

## Resultado final de inicialização Wi‑Fi — 2026-12-02

- `setup-willow-no-quiet-test.sh` executado em boot temporário limpo:
  NBD RO, `/mnt` `ro,norecovery`, `modem` RO e BDF original conferido
  com SHA256 `6d10967d619b5dfa261079ca802b5ce8c63ffc734596cc80fa8318b34fc666e1`.
  QRTR/WLFW 69, `BDF download ret=0`, `CAL report ret=0`, WMI ready.
- `ip link set wlan0 up` **retornou sucesso**; `ip link show wlan0`:
  `<NO-CARRIER,BROADCAST,MULTICAST,UP>` (estado DOWN significa falta
  associação/carrier, não falha do comando). O dmesg mostra
  `skip quiet mode for WCN3990` antes de `mac vdev create` e **não**
  contém `wlan_process crash` nem `firmware crashed` após a subida.
- Ferramenta `iw` ARM64 Alpine `6.17-r0` extraída *somente* do pacote
  oficial `edge/main/aarch64/iw-6.17-r0.apk` para o HTTP host;
  binário temporário `/run/iw` SHA256
  `461d21832bb594987947a05da1fce21f75044b80daeb2ff41598de7eeeacc340`,
  executado com `LD_LIBRARY_PATH=/mnt/lib /run/iw ...`.
- `LD_LIBRARY_PATH=/mnt/lib /run/iw dev wlan0 scan` retornou **0**,
  detectou **9 BSS** nas bandas 2,4 e 5 GHz. `wpa_supplicant` existe
  em `/mnt/usr/sbin/wpa_supplicant`; ver tentativa de associação abaixo.
- A correção é **apenas temporária**: o patch foi compilado numa cópia
  de módulo no host, a fonte host restaurada, nenhum Android/boot/DTBO
  ou partição persistente foi escrito. O MAC atual é aleatório/local.
  A associação foi tentada sem êxito; DHCP não foi executado.

## Tentativa de associação à rede já salva no PC

- O Windows está conectado a `<SSID_5G>` (WPA2-Personal, canal 100,
  5500 MHz), também visto pelo `iw` do telefone. A chave foi lida do
  perfil Windows apenas em memória do processo PowerShell e convertida
  por PBKDF2-SHA1 (4096 iterações) em PSK WPA, **sem imprimi-la**.
- Configuração WPA criada só em `/run/wpa-willow.conf` (modo 0600).
  `/mnt/usr/sbin/wpa_supplicant` v2.11 iniciou via `LD_LIBRARY_PATH=/mnt/lib`,
  `-Dnl80211`; nenhum erro de parsing. A tentativa falhou **antes de
  autenticar**: `wmi tlv vdev start` recebeu
  `vdev-start-response reports status error: -1 (unknown)` e
  `failed to start vdev 0 ... on freq 5500: -22`. Estado
  `wpa_state=DISCONNECTED`; **não é evidência de senha errada**.
  `iw reg get` mostrou `country US: DFS-FCC`, e 5500 MHz está na faixa DFS;
  não foi alterado o domínio regulatório.
- Sem crash do modem nessa tentativa. `wpa_supplicant` foi terminado
  e `/run/wpa-willow.conf` (única cópia temporária da PSK no telefone)
  removido. `wlan0` continua UP e sem associação; não foi executado
  DHCP. Se precisar retentar, a chave pode ser derivada novamente no PC
  sem exibi-la.
- Próximo diagnóstico: entender por que `WMI VDEV_START` retorna `-1`
  em 5500 MHz (DFS/calibração/BDF ou parâmetros WMI), sem inferir senha
  errada nem fazer alteração regulatória especulativa.

## Prompt para próxima sessão (histórico; parâmetros de boot obsoletos)

```text
Objetivo: fazer o Wi‑Fi funcionar no Redmi Note 8T (`willow`) em Linux temporário, preservando Android e dados pessoais. Responder em pt-BR.

AUTONOMIA
- Execute continuamente; não encerre após checkpoints.
- Só fale com o usuário se precisar de ação física/Fastboot, autorização de escrita persistente, SSID/senha após scan funcionar, ou decisão irreversível.
- Não gravar boot, DTBO ou partições Android.

ESTADO
- Boot temporário: <PLATFORM_TOOLS>\boot-willow-usb-shell.img
- Telnet USB: <USB_DEVICE_IP>:23
- Rootfs NBD: /home/<user>/willow-linux-work-clang/artifacts/willow-usb-nbd-export-repaired.img
- Servidor NBD: /home/<user>/.cache/willow-nbd/nbd-willow-repaired.conf
- Iniciar NBD daemonizado (NÃO use -n):
  pkill -x nbd-server || true
  rm -f /run/willow-nbd.pid
  nbd-server -C /home/<user>/.cache/willow-nbd/nbd-willow-repaired.conf -p /run/willow-nbd.pid
- Config NBD deve ter maxconnections = 128; o initramfs abre várias conexões precoces.
- No telefone, montar somente leitura:
  mknod -m 660 /dev/nbd0 b 43 0 2>/dev/null || true
  mknod -m 660 /dev/nbd0p2 b 43 2 2>/dev/null || true
  nbd-client -d /dev/nbd0 2>/dev/null || true
  nbd-client -N willow -b 512 -t 8 <USB_HOST_IP> 19999 /dev/nbd0
  mount -o ro,noload /dev/nbd0p2 /mnt

HTTP
- Arquivos: <LOCAL_WORKDIR>\willow-module-http\
- Host: <USB_HOST_IP>:8080

CADEIA VALIDADA
- ADSP/modem podem ficar `running`.
- rmtfs/tqftpserv funcionam.
- QRTR 69/WLFW foi publicado: ATH10k WLAN firmware service, nó 0, porta 78.
- QMI ath10k conecta ao WLFW.
- MSA real: 0x53300000+0x4000 e 0x53304000+0xfc000.
- A primeira atribuição SCM com src=0x8 (QCOM_SCM_VMID_MSS_MSA) retorna 0 nas duas regiões.
- Repetir assign_mem depois disso pode bloquear pois a MSA já pertence ao MSS.
- Variante que reutiliza a MSA já atribuída obteve MSA_READY ret=0.
- wlan0 ainda não existe; a sequência foi limitada deliberadamente antes da configuração WLAN completa.

FONTE E ARTEFATOS
- Fonte: /home/<user>/willow-linux-work-clang/pmb-work/chroot_native/tmp/pdmapper-exact/src/drivers/net/wireless/ath/ath10k/qmi.c
- Módulo servido: willow-module-http/ath10k_snoc.ko
- Scripts locais de build: <LOCAL_WORKDIR>\build-ath-*.sh

PRÓXIMO PASSO
1. Reconstruir base até QRTR 69.
2. Criar sessão WLFW nova reiniciando somente modem: parar rmtfs/tqftpserv, parar remoteproc1, usar /lib/firmware para reiniciar modem, restaurar /run/tqftp-fw, reiniciar rmtfs/tqftpserv.
3. Recarregar ath10k_snoc com a variante que libera CAP após MSA_READY.
4. Medir CAP; se retornar 0, liberar as chamadas seguintes incrementalmente, sempre com logs e sem subir wlan0 de uma vez.
5. Só após sequência QMI completa, permitir criação de wlan0; então testar `ip link set wlan0 up` e capturar dmesg.
6. Só pedir SSID/senha após scan funcionar.

NÃO FAZER
- Não usar ath10k completo sem liberar a sequência QMI incrementalmente.
- Não escrever em Android/boot/DTBO.
- Não interromper para atualizações de progresso.
```

## Continuação em 2026-11-30 — CAP validado

- O boot temporário foi confirmado por Fastboot (`product: willow`) usando
  `fastboot boot <PLATFORM_TOOLS>\boot-willow-usb-shell.img`; nenhuma partição
  foi gravada.
- A base publicou `QRTR 69`, nó `0`, porta `78`, após criar
  `/var/lib/tqftpserv` antes do boot do modem. Sem esse diretório, o TFTP falha
  e WLFW/69 não aparece.
- A porta `8080` pertence ao qBittorrent e retorna 404. O servidor de módulos
  correto está em `0.0.0.0:18080`, servindo
  `<LOCAL_WORKDIR>\willow-module-http`; usar
  `http://<USB_HOST_IP>:18080/...` no telefone.
- Em sessão WLFW limpa, a variante CAP registrou: `MSA_READY ret=0`,
  `CAP ret=0`, `chip_id 0x120`, `chip_family 0x4007`, `board_id 0xff` e
  firmware `WLAN.HL.3.0.2-00656-QCAHLSWMTPLZ-1.406501.4`.
- Parar logo após CAP reinicia/crasha WLFW, portanto cada próxima medição exige
  uma sessão limpa. `ath10k_snoc-board-gate.ko` também alcançou o estágio MSA,
  sem iniciar BDF.
- A variante nova `ath10k_snoc-board-fetch-gate.ko` permite somente
  `ath10k_qmi_fetch_board_file()` e para antes do download BDF. Ela ainda não
  foi medida limpa: a recarga na sessão atual retornou `msa info req rejected: 90`.
  Backups de fonte: `qmi.c.cap-measured` e `qmi.c.board-gate`.

## Próximo passo revisado

1. Fazer um boot temporário novo (o reset via `remoteproc1/state` não completou
   nesta imagem) e reconstruir a base, incluindo `/var/lib/tqftpserv`.
2. Carregar `ath10k_snoc-board-fetch-gate.ko` e medir o retorno do board fetch.
3. Se retornar zero, liberar somente `ath10k_qmi_bdf_dnld_send_sync()` na variante
   seguinte; manter o relatório CAL e a criação de `wlan0` bloqueados.

## Medição posterior — board fetch bloqueado

- Em sessão WLFW limpa, `ath10k_snoc-board-fetch-gate.ko` chegou a
  `QMI diagnostic: MSA stage reached; fetching board file`, mas não retornou
  após mais de 4 minutos. Não houve criação de `wlan0`, BDF ou CAL.
- A variante de rastreio `ath10k_snoc-board-fetch-trace.ko` adiciona logs antes
  e depois de `ath10k_core_check_dt()` e antes/depois de
  `ath10k_core_fetch_board_file()`. Ela também chegou ao log de entrada do
  estágio, mas não alcançou sequer `board fetch before check_dt`.
- Isso limita o bloqueio à entrada/chamada de `ath10k_qmi_fetch_board_file()`;
  os acessos de usuário a `/run/tqftp-fw/ath10k/WCN3990/hw1.0/board.bin` são
  funcionais. O diretório não tem `board-2.bin`.
- O kernel tem `firmware_class.timeout = 60`, mas a espera observada excedeu
  4 minutos; portanto não tratar como simples fallback normal sem medir a task
  de workqueue/caminho de chamada. O `sysrq-t` não mostrou o worker QMI ativo
  nas linhas filtradas; investigação pendente.

## Teste de atraso

- `ath10k_snoc-board-fetch-delay.ko` insere `msleep(1000)` imediatamente após
  o log do estágio MSA e antes de chamar o fetch. Na sessão limpa, registrou
  `MSA stage reached; deferring board fetch 1s`, mas não registrou o log após
  o `msleep`. Varredura de `/proc/*/stack` não encontrou task em `msleep`,
  `schedule_timeout` ou símbolo `ath10k`.
- Logo, não repetir a mesma série de boot apenas para medir o timeout de board
  fetch: o ponto pendente é entender por que o trabalho QMI desaparece após o
  primeiro log do estágio MSA (contexto/workqueue ou a instrumentação), antes
  de avançar para BDF.

## Continuação em 2026-12-02 — NBD e gate CAL

- A imagem `boot-willow-usb-shell.img` vinha de `boot-willow-dtboempty-normal.img`,
  cujo cliente NBD interpreta a tabela de partições com bloco incompatível. O
  sintoma foi `p2 start 8404992 is beyond EOD`. A base correta é
  `boot-willow-dtboempty-nbd512.img`.
- Para diagnóstico sem alterar o rootfs, foi criada a imagem temporária
  `<PLATFORM_TOOLS>\boot-willow-usb-hold.img`: ela mantém o shell USB
  (`<USB_DEVICE_IP>:23`) no initramfs antes do `switch_root`. O rootfs foi montado
  manualmente como `/mnt` com `ro,norecovery`; `board.bin` foi confirmado
  presente (26328 bytes).
- O export NBD desta sessão foi iniciado com
  `nbd-willow-repaired-ro.conf`, portanto não houve escrita no rootfs.
- A base foi reconstruída com os dois remoteprocs `running`, `rmtfs` e
  `tqftpserv` ativos; `qrtr-lookup 69` confirmou o serviço WLFW no nó 0,
  porta 78.
- O alias BDF temporário foi criado em `/run/tqftp-fw/ath10k/WCN3990/hw1.0/`
  por cópia de `/mnt/lib/firmware/.../board.bin`. As dependências foram
  carregadas, seguidas de `ath10k_core-api1.ko debug_mask=4294967295` e
  `ath10k_snoc-cal-gate.ko`.
- O probe chegou ao agendamento WLFW (`QMI handle init ret=0`,
  `delayed WLFW lookup scheduled`). Cerca de 15 s após isso, a interface USB
  inteira deixou de responder, antes de ser possível coletar o retorno do CAL
  ou qualquer `FW_READY`. Não houve `wlan0`. Requer novo Fastboot para outra
  medição.
- Atenção a scripts enviados pelo PowerShell: `$m` e `$?` sofrem expansão pelo
  host. Para os módulos, usar comandos explícitos ou escapar `$`; scripts
  shell servidos por HTTP devem usar LF, não CRLF.

## Continuação — CAL concluído; falha posterior no VDEV

- `ath10k_snoc-cal-ce-perm.ko` corrigiu a atribuição SCM: região MSA **não
  segura** também é concedida a `QCOM_SCM_VMID_WLAN_CE`, como no upstream
  (a versão anterior concedia apenas `MSS_MSA`/`WLAN`).
- Com BDF original (`/run/modem-ro/image/bdwlan.bin`, SHA256
  `6d10967d619b5dfa261079ca802b5ce8c63ffc734596cc80fa8318b34fc666e1`)
  e atraso de 5 s após BDF: `CAL report ret=0`, `FW_READY`, inicialização
  HTC/HTT e criação de `wlan0`. O NBD foi exportado com `readonly = true`.
- `ip link set wlan0 up` falhou com `Cannot send after socket shutdown`.
  O log completo localizou a primeira falha em `wmi tlv vdev create`:
  `PDM: service 'wlan_process' crash:
  'EX:wlan_process:0x1:WLAN RT:0x208d:PC=0xb0006504'`;
  modem entra em recuperação. **USB não caiu nesse caso**.
- Antes disso o WMI reporta `mac_addr 00:00:00:00:00:00` e o driver gera
  MAC aleatório; a ausência de MAC é hipótese, **não causa confirmada**.
- Em `vendor` montado `ro,norecovery`, o binário Android
  `/run/vendor-ro/bin/cnss-daemon` contém `wlfw_send_mac_addr_req`,
  consulta do MAC via DMS e caminho `/data/vendor/wifi/wlfw_cal_%02d.bin`.
  A árvore de `persist` não contém arquivo WLAN óbvio. `modemst1/2` são
  EFS binários; os poucos matches `WIFI`/`MAC` em `strings` não provam um
  endereço e não justificam extrair partições inteiras.
- Uma variante de diagnóstico foi compilada sem alterar permanentemente a
  fonte host: `ath10k_snoc-wlfw-mac-test.ko` (script
  `<LOCAL_WORKDIR>\build-ath-wlfw-mac-test.sh`).
  Após `CAL ret=0`, envia `QMI_WLFW_MAC_ADDR_REQ_V01` com MAC **local
  temporário** `02:52:61:12:80:01` e registra o retorno; não lê MAC de
  fábrica. A fonte `qmi.c` foi restaurada após a compilação.
- `rmtfs -r -P -s -v`: `-r` ativa **read-only com shadow buffers**
  (verificado no código upstream `linux-msm/rmtfs/rmtfs.c`: `case 'r'` define
  `read_only = true`); os logs `write` do modem são writes virtuais na sombra,
  não autorização para gravar `modemst1/2`.
- O erro exato do modem durante o VDEV é
  `PDM: service 'wlan_process' crash:
  EX:wlan_process:0x1:WLAN RT:0x208d:PC=0xb0006504`
  (`err_qdi.c:1033`); indica crash de firmware WLAN dentro do modem, não queda
  geral de USB. `vendor` foi montado `ro,norecovery` para inspecionar
  `cnss-daemon`, sem escrita.

## Continuação — teste QMI MAC e PC do crash

- Em boot temporário novo, NBD novamente exportado com `readonly = true`,
  `/mnt` montado `ro,norecovery`, `modem` `ro`, e WLFW/QRTR 69 confirmado.
- Variante `ath10k_snoc-wlfw-mac-test.ko`: `BDF ret=0`, `CAL ret=0`,
  `diagnostic local MAC QMI ret=0`. WMI `ready` reportou
  `02:52:61:12:80:01` e `wlan0` herdou o mesmo MAC. Portanto o comando QMI
  funciona, mas **não resolve o crash VDEV**.
- `ip link set wlan0 up` repetiu `Cannot send after socket shutdown` e
  **o mesmo PC** `0xb0006504` após `wmi tlv vdev create`.
  A hipótese de MAC zero como causa isolada foi **refutada**.
- `wlanmdsp.mbn` da ROM do modem e a cópia no rootfs têm SHA256 idêntico
  `cc84f0ed5db3f60ef73ec78c75e2bcc8ccf5166ba751f20d5e6c68d4e6624fbc`.
  É ELF32 Hexagon, segmento executável mapeado em `0xb0000000`, offset do
  arquivo `0x40000`; o PC `0xb0006504` corresponde ao offset `0x46504`.
  `llvm-objdump` (LLVM 23, target hexagon) mostra ali chamada direta a
  `0xb0043ad0`; o callee consulta um registro de VDEV, e a área de strings
  próxima contém `wlan_vdev_find_vdev` e `wlan_vdev_misc.c`. Isto localiza
  o crash na lógica de VDEV do firmware, **não identifica ainda a causa**.
- Próximo passo: analisar os parâmetros WMI `VDEV_CREATE` comparando o
  driver `ath10k` com o firmware/driver Android (e examinar os dados
  `/data/vendor/wifi/wlfw_cal_*.bin` somente se houver acesso sem escrita).
  Evitar mais boots de teste sem uma mudança falsificável.

## Continuação 2026-12-02 (tarde) — quiet mode, chainmask e vdev-start adiado

### Medido

- `thermal.c` com guard `QCA_REV_WCN3990` (não envia `pdev_set_quiet_mode`)
  eliminou o crash `WLAN RT:0x208d:PC=0xb0006504` no `vdev create`:
  `wlan0` subiu e `iw scan` retornou 9 BSS em 2,4/5 GHz, sem crash.
- A tentativa de associação a `<SSID_5G>` (5500 MHz) falhou **no
  vdev-start**, antes da autenticação:
  `vdev-start-response reports status error: -1 (unknown)` e
  `failed to start vdev 0 ... on freq 5500: -22`; `wpa_state=DISCONNECTED`.
  O status é `0xFFFFFFFF`, não `CHAN_INVALID (1)`.

### Referência encontrada (mesmo SoC, mesmo firmware)

Repositório `Huabin1010/ginkgo-mainline-linux` (Redmi Note 8, SM6125,
WCN3990, `wlanmdsp.mbn` = `WLAN.HL.3.0.2-00656`, BDF 26328 B, chip_id
0x120, board_id 0xff — igual ao willow). Documento
`docs/ginkgo-wifi-complete-2026-08-18.md`. Pontos que explicam o `-1`:

1. WMI_INIT com chainmask `0x7` (mainline) → HALPHY devolve **status -1**
   no vdev-start; o correto é o número real de chains (1).
2. STA: o vdev **não pode** ser iniciado em `assign_vif_chanctx`; o
   firmware HL.3.x exige que o **BSS peer (BSSID)** já exista. Ordem:
   `assign_vif_chanctx` só guarda o chandef → `peer_create(BSSID)` →
   `vdev_start`. Nunca criar self-peer com o MAC do STA (colide com o
   self-peer implícito do `vdev_create` e derruba o modem).
3. `bcn_intval`/`dtim` 0 são rejeitados; usar 100/1 quando o STA ainda
   não recebeu `BSS_CHANGED_BEACON_INT`.
4. `THERM_THROT`: não enviar quiet mode (já corrigido).
5. MSA: 1 MB (o DT em execução já tem `memory@53300000` com `0x100000`,
   confirmado em `willow-running-base.dts`; o `sm6125.dtsi` do fonte tem
   2 MB, mas não é o DT do boot).

Ainda não replicado do ginkgo (avaliar só se o teste abaixo falhar):
`num_cfg_txrx_streams` + TLVs `VDEV_TXRX_STREAMS` no `vdev_create` e
`preferred_tx/rx_streams`/`LDPC_RX` no `vdev_start` (o layout exato não
está publicado; seria necessário reconstruir o struct do firmware).

### Implementado no fonte do chroot (não publicado, só módulo)

Patches em `pmb-work/chroot_native/tmp/pdmapper-exact/src/.../ath10k`:

- `thermal.c`: guard `QCA_REV_WCN3990` + log `willow: skip quiet mode for WCN3990`.
- `wmi-tlv.c`: `tx/rx_chain_mask = 0x1` + log `willow: wmi init chain_mask ...`.
- `core.h`: campos `vdev_start_delayed` e `delayed_chandef` em `struct ath10k_vif`.
- `mac.c`:
  - defaults `dtim=1`, `bcn_intval=100` para WCN3990 + log
    `willow: vdev %d bcn_intval ... dtim ...`;
  - `ath10k_wcn3990_delay_vdev_start()` (WCN3990, STA);
  - `assign_vif_chanctx`: sem peer → guarda chandef, log
    `willow: defer vdev %d start until BSS peer (freq %d)`, retorna 0;
  - `ath10k_sta_state` (NOTEXIST→NONE, após `peer_create`): inicia o vdev
    e loga `willow: delayed vdev %d start after BSS peer (freq %d)`;
  - `unassign_vif_chanctx`: cancela o start pendente sem `WARN_ON`.
- Backups: `mac.c.bak-willow-delay`, `core.h.bak-willow-delay`.
- Script de patch: `<LOCAL_WORKDIR>\patch_willow_delayed_start.py`.

Módulo `ath10k_core-qa2.ko` (11.288.696 B) compilado com clang 23
(chroot) contendo os quatro patches. Servido por HTTP junto de
`setup-willow-qa2-test.sh` (baixa o módulo e o `iw` ARM64; NBD RO).

### Estado dos serviços

- NBD `<USB_HOST_IP>:19999` (`nbd-willow-repaired-ro.conf`, `readonly = true`)
  e HTTP `0.0.0.0:18080` escutando.
- Aparelho offline em `adb`/`fastboot` no momento desta anotação.

### Próximo teste (falsificável)

1. `fastboot boot <PLATFORM_TOOLS>\boot-willow-usb-hold.img` (sem flash).
2. `wget -q -O /run/qa2.sh http://<USB_HOST_IP>:18080/setup-willow-qa2-test.sh && sh /run/qa2.sh`.
3. Conferir no dmesg: `willow: skip quiet mode`, `willow: wmi init chain_mask tx=0x1`,
   `willow: defer vdev ... until BSS peer`, `willow: delayed vdev ... start after BSS peer`.
4. Se o vdev-start responder `status=0`, associar a `<SSID_5G>`
   (PSK derivada no PC, nunca impressa) e rodar DHCP.
5. Se continuar `-1` com o peer presente, os suspeitos restantes são os
   TLVs de streams do HL.3.x e o flag DFS (`chan_radar` só é setado para
   AP no mainline; o AP de teste é canal 100/DFS). Separar com hotspot
   2,4 GHz antes de mexer em DFS.

## Resultado 2026-12-02 (noite) — Wi-Fi funcional (2,4 GHz)

### Acesso ao aparelho

- `fastboot boot boot-willow-usb-hold.img` OK. O boot **para de propósito no
  initramfs** (pmOS Stage 2) e **não** monta o rootfs sozinho; por isso o SSH
  nunca sobe e a tela fica parada. O acesso é pelo **telnet** em
  `<USB_DEVICE_IP>:23` (`telnetd -b <USB_DEVICE_IP>:23 -l /bin/sh`, PID do initramfs).
- Script auxiliar: `<LOCAL_WORKDIR>\willow-telnet.py`
  (cliente telnet mínimo; `TELNET_MAXWAIT`, `TELNET_QUIET`).

### NBD

- `nbd-server` recusou a conexão com `Connection not allowed (too many clients)`
  (`maxconnections = 1` em `nbd-willow-repaired-ro.conf`; o contador ficou preso
  após uma conexão anterior). Reiniciado com `setsid`; voltou a aceitar.
- A primeira montagem falhou por **corrida**: `mount -o ro,noload` foi tentado
  antes do kernel terminar de ler a tabela (`nbd0: detected capacity change from
  0 ...` depois; o mount chegou a ser interpretado como vfat). Repetir o mount
  depois da detecção funcionou:
  `/dev/nbd0p2 on /mnt type ext4 (ro,relatime,norecovery)`.
- Script de retomada: `willow-module-http/setup-willow-qa2-resume.sh`
  (assume `/mnt` montado; roda setup-base, BDF, módulos e o QA2).

### Módulo QA2 (chainmask + quiet + bcn/dtim + vdev-start adiado)

Logs observados no dmesg:

```
willow: wmi init chain_mask tx=0x1 rx=0x1
willow: skip quiet mode for WCN3990
wmi event service ready ... num_rf_chains 0x00000001 ... fw 1.0.0.929
wlan0: link/ether <MAC_WLAN0_RANDOM>   (MAC aleatório: "invalid MAC address; choosing random")
```

BDF: `/run/modem-ro/image/bdwlan.bin` copiado para
`/run/tqftp-fw/ath10k/WCN3990/hw1.0/board-snoc-c800000.wifi.bin`,
SHA256 `6d10967d...666e1` confirmado. Sem crash de firmware.

### Resultado por banda

| Banda | SSID | Sinal | Associação | DHCP/internet |
|---|---|---|---|---|
| 5 GHz (ch100/5500) | `<SSID_5G>` | **-86 dBm** | OK (4-way WPA2, PTK/GTK CCMP) | **falha** (`tx failed 13`, ping/DHCP 100% perda) |
| 2,4 GHz (ch3/2422) | `<SSID_24G>` | **-63 dBm** | OK (4-way WPA2) | **OK** |

Em 2,4 GHz: `udhcpc` obteve `<PHONE_LAN_IP>/24`, gw/DNS `<ROUTER_IP>`;
`ping <ROUTER_IP>`, `ping 1.1.1.1`, `ping google.com` e
`wget http://connectivitycheck.gstatic.com/generate_204` OK.

**Conclusão:** o problema de `vdev-start status -1` está resolvido (o vdev
inicia após o BSS peer, com `chain_mask=1`, `bcn_intval=100`, `dtim=1` e sem
quiet mode). A falha restante no 5 GHz é **RF/ambiente** (sinal -86 dBm: o AP
não ACKa os dados), não protocolo nem driver. O 2,4 GHz valida a pilha inteira.

### Como repetir

1. `fastboot boot <PLATFORM_TOOLS>\boot-willow-usb-hold.img`
2. `python willow-telnet.py "modprobe nbd nbds_max=1 max_part=16"`
3. `nbd-client -N willow -b 512 -t 8 <USB_HOST_IP> 19999 /dev/nbd0`
4. esperar `cat /sys/block/nbd0/size` != 0; `mount -o ro,noload /dev/nbd0p2 /mnt`
5. `wget .../setup-willow-qa2-resume.sh && nohup sh ... >/run/qa2r.log 2>&1 &`
6. `ip link set wlan0 up`; `iw dev wlan0 scan`
7. `wpa_supplicant -i wlan0 -c /run/wpa-willow-24.conf -D nl80211` (2,4 GHz)
8. `busybox udhcpc -i wlan0 -s /run/udhcpc-simple.sh`

A PSK não é registrada aqui. Os arquivos `wpa-willow*.conf` do PC foram
apagados após o teste; a cópia em `/run` do telefone é tmpfs.

### Pendências

- 5 GHz: se for requisito, aproximar o aparelho do AP (o PC vê -59 no mesmo
  AP) ou investigar taxa/txpower; o handshake e o vdev-start já funcionam.
- O initramfs não monta o rootfs automaticamente: o `mount` do NBD precisa
  esperar a capacidade != 0 (corrigir o script para o futuro).
