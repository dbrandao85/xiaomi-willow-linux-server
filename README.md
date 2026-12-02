# Xiaomi Willow Linux Server

Notas, scripts e patches para rodar Linux (base **Nura/postmarketOS**) como **servidor headless** no **Xiaomi Redmi Note 8T** (`xiaomi-willow`, SM6125 / Snapdragon 665).

> **Status:** WIP / notas de bring-up. Este repositório não é afiliado ao Nura nem ao postmarketOS.

## Objetivo

Usar o willow como servidor Linux pequeno, sem função de smartphone, com:

- HD externo via USB OTG (hub USB-C com PD pass-through);
- Serviços: `qbittorrent-nox`, `Samba`, `Jellyfin`;
- Jellyfin em **Direct Play** (sem transcode por enquanto).

## O que já foi validado

Ambiente temporário (boot via `fastboot boot`, initramfs, rootfs NBD somente leitura, sem flash em partições persistentes):

- Wi‑Fi 2,4 GHz: associação WPA2, DHCP, DNS e HTTP OK.
- Wi‑Fi 5 GHz: handshake OK; em sinal fraco HT/VHT apresentou falhas de TX/ACK; modo legado 802.11a (`disable_ht=1`, `disable_vht=1`) ficou estável.
- Driver: ath10k/WCN3990 SNOC com módulo QA2 (chainmask 1x1 de `num_rf_chains`, quiet mode desativado para WCN3990, defaults bcn/dtim, `vdev-start` adiado até peer BSSID).

Detalhes sanitizados: [`docs/willow-wifi-handoff.md`](docs/willow-wifi-handoff.md).

## Plano

O plano de execução está em [`docs/willow-server-plan.md`](docs/willow-server-plan.md). Resumo:

1. **Fase 0/1** — Inventário e teste físico OTG + PD pass-through + HD.
2. **Fase 2** — Instalação persistente do Nura.
3. **Fase 3** — Rede/SSH (Ethernet USB preferível; Wi‑Fi com QA2).
4. **Fase 4** — HD ext4, fstab por UUID, swap no HD.
5. **Fase 5** — qBittorrent-nox, Samba, Jellyfin (Direct Play).
6. **Fase 6** — Firewall, backup, monitoramento, robustez.

## Estrutura

```text
docs/
  willow-server-plan.md      # plano de ação
  willow-wifi-handoff.md     # handoff técnico sanitizado
patches/                     # patches (quando adicionados), com provenance/licença
scripts/                     # scripts auxiliares (quando adicionados)
LICENSE                      # licença do conteúdo original deste repo
NOTICE.md                    # atribuições e licenças de terceiros
```

## Avisos importantes

- **Sem garantia.** Use por sua conta e risco. Evite gravar partições/boot até ter validação clara.
- **Segurança**: não publique PSKs, senhas, tokens, MACs reais, BSSIDs, seriais ou backups de partições.
- **Nura upstream**: o projeto Nura não aceita PRs com desenvolvimento assistido por IA. Este repositório é independente e serve como espaço de trabalho/comunidade; antes de enviar algo upstream, revise a política do projeto alvo e reimplemente/valide conforme necessário.
- **Licenças**: o conteúdo original deste repo está sob MIT (ver `LICENSE`). Arquivos/patches derivados de terceiros mantêm suas licenças originais (ver `NOTICE.md`).

## Atribuições

- [Nura pmaports](https://gitlab.nura.eco/nura/pmaports) — base de device packaging/estado do willow (GPL-3.0 no repositório).
- [postmarketOS](https://postmarketos.org/) — ecossistema e convenções.
- Linux kernel / ath10k — patches de driver seguem a licença do kernel (GPL-2.0).