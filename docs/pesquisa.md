# Pesquisa técnica — Ubuntu 26.04 (Resolute) para Radxa Dragon Q6A

> Registro do levantamento feito antes de começar o build, para não perdermos o contexto entre sessões.

## 1. Hardware

A Dragon Q6A **não é Rockchip** (diferente da maioria das SBCs da Radxa) — é baseada no **Qualcomm QCS6490**:

- CPU: 1x Kryo Gold Plus @2.7GHz + 3x Kryo Gold @2.4GHz + 4x Kryo Silver @1.9GHz (tri-cluster "1+3+4")
- GPU: Adreno 643 (OpenGL ES 3.2, Vulkan 1.3, OpenCL 2.2)
- NPU: Hexagon DSP + Hexagon Tensor Accelerator, até 12 TOPS
- Boot: 32MB QSPI NOR Flash (bootloader Qualcomm — XBL/ABL), botão físico de **EDL** (Emergency Download) para recovery de baixo nível
- Armazenamento: microSD, eMMC (módulo), UFS (módulo), M.2 M-Key 2230 NVMe SSD
- HDMI 2.0 até 4K@30, 1x MIPI DSI, 3x MIPI CSI
- Áudio: P2 4 polos (fone+mic), saída estéreo (aciona fone de 32Ω diretamente) — **sem chip codec dedicado** listado
- Fonte: [docs.radxa.com/en/dragon/q6a](https://docs.radxa.com/en/dragon/q6a)

Boot priority documentada: **USB > microSD > NVMe SSD > eMMC > UFS**.

Fluxo de gravação em NVMe (o que vamos usar com os cases Thunderbolt): SSD no case → grava a imagem raw (`.img` extraído do `.img.xz`) via `dd`/Balena Etcher → SSD no slot M.2 da Q6A → liga. **Sem necessidade de EDL/QDL** no fluxo normal — confirmado em [docs.radxa.com/.../install-system/nvme-system/nvme-reader](https://docs.radxa.com/en/dragon/q6a/getting-started/install-system/nvme-system/nvme-reader). Igual ao fluxo que vocês já usam com a Kali.

## 2. Causa raiz dos dois problemas relatados

### 2.1 HDMI para de funcionar depois do update

Não é bug da placa específica. A própria Radxa avisa na doc oficial ([Quick Start](https://docs.radxa.com/en/dragon/q6a/getting-started/quickly-start)):

> "Upgrading with `sudo apt update && sudo apt upgrade` may result in incomplete updates or unexpected system issues."

Recomendam usar `sudo rsetup` → System → System Update em vez de apt puro. Hipótese: kernel/DTB/firmware precisam ser atualizados como conjunto atômico, e apt normal desalinha essas peças (pacote de kernel novo sem o DTB/firmware correspondente, por exemplo).

**Implicação pro nosso build:** empacotar kernel + DTB + firmware como um conjunto coeso (é exatamente o que os pacotes `linux-image-*` / `linux-dtb-*` do Armbian fazem) e ter cuidado com upgrades futuros — não é algo que resolvemos "de uma vez", é uma prática a manter.

### 2.2 Áudio não funciona (problema que apareceu na imagem Kali)

O link do fórum ([warpme/minimyth2](https://github.com/warpme/minimyth2/tree/master/script/kernel/linux-7.0/files)) está **404 — não existe mais** — e mesmo que existisse, minimyth2 é uma distro para roteadores x86, sem relação com DSP de áudio Qualcomm. **Não é o caminho certo.**

A causa raiz real, confirmada em dois commits recentes do Armbian especificamente para esta placa:

1. **[armbian/firmware#129](https://github.com/armbian/firmware/pull/129)** — os blobs `adsp.mbn`/`cdsp.mbn` (firmware do DSP de áudio/compute da Qualcomm) estavam incorretos e travavam o DSP. Corrigido usando os blobs certos via `linux-firmware`.
2. **[armbian/build#10019](https://github.com/armbian/build/pull/10019)** (merged 22/06/2026) — o `alsa-ucm-conf` de fábrica não tem o "DMI matcher" da Radxa, então o ALSA nunca reconhece a placa de som certa e cai num dummy sink. Corrigido com um backport `alsa-ucm-conf` da Radxa.

Existe até uma topologia de áudio (grafo AudioReach) já pronta para esta placa exata: [`QCS6490-Radxa-Dragon-Q6A.m4`](https://github.com/linux-msm/audioreach-topology/blob/main/QCS6490-Radxa-Dragon-Q6A.m4) e o binário `QCS6490-Radxa-Dragon-Q6A-tplg.bin`.

Arquivos de firmware exatos necessários (confirmado lendo o `config/boards/radxa-dragon-q6a.conf` do Armbian, ver §3):

```
qcom/qcs6490/a660_zap.mbn                              # GPU
qcom/a660_sqe.fw                                       # DPU
qcom/a660_gmu.bin                                      # GPU GMU
qcom/qcm6490/qupv3fw.elf                               # I2C/SPI/UART (QUP serial engines)
qcom/qcs6490/radxa/dragon-q6a/adsp.mbn                 # DSP de áudio (remoteproc0)
qcom/qcs6490/radxa/dragon-q6a/cdsp.mbn                 # DSP de compute (remoteproc1)
qcom/qcs6490/QCS6490-Radxa-Dragon-Q6A-tplg.bin         # topologia de áudio (AudioReach/UCM)
```

Pacote ALSA UCM com o matcher da Radxa (deb direto, sem precisar compilar):
```
https://github.com/radxa-pkg/alsa-ucm-conf/releases/download/1.2.16.1-radxa-1/alsa-ucm-conf_1.2.16.1-radxa-1_all.deb
```

## 3. Decisão de arquitetura: kernel mainline via Armbian

A Radxa só oferece **"Radxa OS"** como imagem oficial (é o Ubuntu customizado deles — o `noble_gnome` que já temos). **Armbian é listado oficialmente como opção "third-party"** endorsada pela própria Radxa para esta placa ([radxa.com/products/dragon/q6a](https://radxa.com/products/dragon/q6a/)).

O Armbian mantém suporte ativo e mainline pra essa placa (maintainer: HeyMeco SuperKali, board "introduced 2025"):

- Kernel fonte real: **`https://github.com/radxa/kernel.git`, branch `linux-6.18.2`** (target "current"; havia uma referência a um repo `nascs/*` vinda de uma busca na web que **não existe / é falsa** — descartada depois de verificar).
- Poucos patches por cima do fork da Radxa (`patch/kernel/archive/qcs6490-6.18/`: só 1 patch de compat glibc + patching_config.yaml) — a maior parte do suporte de hardware já está upstream.
- **Bootloader: GRUB (UEFI arm64) + extensão `grub-with-dtb`**, não U-Boot raw — `BOOTCONFIG="none"` no board config. Isso bate com o fato de a placa rodar Windows 11 IoT (UEFI real) e simplifica MUITO nosso processo de imagem: é o mesmo esquema de boot de uma Ubuntu Server arm64 UEFI "genérica", só com o detalhe do DTB.
- Firmware completo via `linux-firmware` + os blobs específicos listados acima (`BOARD_FIRMWARE_INSTALL="-full"`).
- Config real do board: `config/boards/radxa-dragon-q6a.conf` no repo `armbian/build` (clonado em `armbian-build/` — está no `.gitignore`, não versionado aqui).

**Trade-off aceito:** a NPU Hexagon (aceleração de IA, 12 TOPS) depende de blobs proprietários (QAIRT/FastRPC) que só têm suporte maduro no kernel vendor ~6.8, não no mainline 6.18. Fica de fora da Fase 1 (Server); revisitamos depois se for necessário.

## 3.1 Correção de rota: o bootloader real é systemd-boot, não GRUB (confirmado no hardware)

Inspecionamos ao vivo o SSD de testes (`nvme1n1`, no case USB/Thunderbolt) que tinha a instalação da **Kali** de vocês. Isso revelou o boot chain real usado de fato pela Radxa, e corrigiu uma suposição errada do §3 (que veio só da leitura do `qcs6490.conf` do Armbian, que usa GRUB por ser um framework genérico multi-placa):

**Tabela de partições real (GPT):**

| Partição | FS | Label | Tamanho | GUID de tipo |
|---|---|---|---|---|
| `nvme1n1p1` | FAT16 | `config` | 16MB | Linux filesystem (genérico) — é a área de config do `rsetup` (`config.txt`/`before.txt`/`after.txt`, ver [radxa-pkg/rsetup](https://github.com/radxa-pkg/rsetup)), não é essencial pro boot |
| `nvme1n1p2` | FAT32 | `efi` | 1GB | **ESP real** (`c12a7328-f81f-11d2-ba4b-00a0c93ec93b`) |
| `nvme1n1p3` | ext4 | `rootfs` | resto do disco | Linux filesystem |

**Dentro da ESP:** não tem GRUB — é **systemd-boot** puro (Boot Loader Specification, type #1):

```
/EFI/BOOT/BOOTAA64.EFI              # fallback
/EFI/systemd/systemd-bootaa64.efi   # o bootloader real
/loader/loader.conf                 # "timeout 3"
/loader/entries/RadxaOS-6.18.2-3-qcom.conf
/RadxaOS/6.18.2-3-qcom/linux                       # kernel
/RadxaOS/6.18.2-3-qcom/initrd.img-6.18.2-3-qcom    # initrd
/RadxaOS/6.18.2-3-qcom/dtbo/*.dtbo.disabled        # overlays opcionais (câmeras, displays, PoE HAT...)
```

Entrada BLS real (gerada por `/usr/lib/kernel/install.d/90-loaderentry.install`, ou seja, é o `kernel-install` padrão do systemd — nada customizado):

```
title      Ubuntu 24.04.4 LTS
version    6.18.2-3-qcom
options    root=UUID=a03a5c05-3365-4811-a1dd-f1776983aa76 console=ttyMSM0,115200n8 quiet splash loglevel=4 rw earlycon consoleblank=0 console=tty1 coherent_pool=2M irqchip.gicv3_pseudo_nmi=0 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 kasan=off
linux      /RadxaOS/6.18.2-3-qcom/linux
initrd     /RadxaOS/6.18.2-3-qcom/initrd.img-6.18.2-3-qcom
```

**Importante — não existe nenhum `.dtb` na ESP nem linha `devicetree=` na entrada.** O firmware (ABL/UEFI da Qualcomm) entrega o device tree direto pro kernel via tabela de configuração EFI (`EFI_DTB_TABLE_GUID`) — o mesmo mecanismo que permite essa placa rodar Windows 11 IoT. O stub EFI do kernel arm64 (`drivers/firmware/efi/libstub`) já sabe usar isso automaticamente. **Ou seja: não precisamos gerenciar DTB no bootloader**, só garantir que o kernel tenha `CONFIG_EFI` + suporte a essa placa (`linux-dtb-*` do Armbian só seria necessário se fôssemos usar GRUB; para systemd-boot/BLS puro nem precisamos instalá-lo).

**Decisão atualizada:** vamos usar `bootctl install` (systemd-boot) + o `kernel-install`/BLS padrão do Ubuntu em vez de GRUB — é mais simples, é o que já funciona de verdade nessa placa, e o Ubuntu 26.04 já traz esse mecanismo de fábrica (basta os pacotes `systemd-boot` + hooks de `/etc/kernel/install.d/` estarem presentes).

## 3.2 Causa raiz do áudio confirmada ao vivo (não é só teoria)

Com a partição rootfs da Kali montada (somente leitura), fomos direto no ponto: `/usr/share/alsa/ucm2/conf.d/qcs6490/QCS6490-Radxa-Dragon-Q6A.conf` é um **symlink quebrado**:

```
QCS6490-Radxa-Dragon-Q6A.conf -> ../../Qualcomm/qcs6490/QCS6490-Radxa-Dragon-Q6A/QCS6490-Radxa-Dragon-Q6A.conf
```

O diretório de destino (`Qualcomm/qcs6490/QCS6490-Radxa-Dragon-Q6A/`, que teria o `HiFi.conf` e a definição de PCM) **não existe** no `alsa-ucm-conf 1.2.15.3-1` (versão stock instalada). Bate 100% com a descrição do fix do Armbian — não é só teoria, é o bug batendo na nossa frente. Vamos instalar o backport da Radxa (`alsa-ucm-conf 1.2.16.1-radxa-1`, ver §2.2) em vez do pacote stock do Ubuntu.

Também confirmamos e copiamos os blobs de firmware reais direto dessa instalação (fonte mais confiável que tentar montar a partir do linux-firmware.git puro) para [`artifacts/firmware-qcs6490-dragon-q6a/`](../artifacts/firmware-qcs6490-dragon-q6a/): `adsp.mbn`, `cdsp.mbn`, `QCS6490-Radxa-Dragon-Q6A-tplg.bin`, `a660_zap.mbn` (GPU), `a660_gmu.bin.zst`/`a660_sqe.fw.zst` (GPU GMU / DPU), `qupv3fw.elf` (QUP serial engines) e o firmware do WiFi6/BT (`ath11k/WCN6750/hw1.0/qcm6490/wpss.mbn.zst` + `board-2.bin.zst` — o chip companion é o **WCN6750** via `ath11k`, já mainline; a extensão `radxa-aic8800` do Armbian é para um dongle USB opcional, não o WiFi onboard).

> Nota de licença: são blobs binários da Qualcomm redistribuídos pela própria Radxa (mesmo termo do `linux-firmware.git`). Ok para nosso pipeline de build; ao publicar a imagem final, incluir o aviso de licença (`WHENCE`/`LICENSE.qcom`) como o `linux-firmware` faz.

## 4. Primeiro resultado concreto

Rodamos (dentro de container Docker, gerenciado automaticamente pelo próprio Armbian Build Framework — nosso host é Ubuntu 26.04 "Resolute", não Debian Trixie nativo):

```bash
./compile.sh kernel BOARD=radxa-dragon-q6a BRANCH=current
```

Isso baixou (via cache remoto do Armbian, `ghcr.io/armbian/os/kernel-qcs6490-current`) os pacotes já compilados do kernel 6.18.2 para esta placa em ~1 minuto. Ficaram em [`artifacts/kernel-current-qcs6490/`](../artifacts/kernel-current-qcs6490/):

- `linux-image-current-qcs6490_*_arm64.deb`
- `linux-dtb-current-qcs6490_*_arm64.deb` (inclui `qcom/qcs6490-radxa-dragon-q6a.dtb`)
- `linux-headers-current-qcs6490_*_arm64.deb`
- `linux-libc-dev-current-qcs6490_*_arm64.deb`

## 4.1 Kernel + firmware + fix de áudio instalados no rootfs (verificado)

Rodando [scripts/02-install-kernel-firmware.sh](../scripts/02-install-kernel-firmware.sh) (mesmo esquema Docker + `qemu-aarch64-static` do script anterior): instalamos `linux-image`/`linux-dtb` current-qcs6490, o `linux-firmware` completo do Ubuntu, sobrepusemos com os blobs verificados da Q6A (§3.2), e instalamos o `alsa-ucm-conf` da Radxa.

Duas pedras no caminho, ambas resolvidas:
- O rootfs mínimo não tinha `wget`/`ca-certificates` — adicionado ao script.
- `alsa-ucm-conf` ficou "half-installed" por faltar `libasound2t64` (rootfs mínimo não tem libs de ALSA) — resolvido com `apt-get install -f`. **Nota (rebuild da v1.0.1):** esse `apt-get -f install -y` tinha sido rodado manualmente na hora, mas não tinha ficado gravado em [scripts/lib/inner-provision.sh](../scripts/lib/inner-provision.sh) — o script reproduzível (`./scripts/build.sh`) reproduzia o erro do zero. Corrigido de vez no script (`dpkg -i ucm.deb || true` + `apt-get -f install -y` logo depois), achado ao reconstruir a imagem Desktop do zero pra validar o fix de áudio (§9).

**Verificação final — o symlink que estava quebrado na Kali agora resolve de verdade:**

```
usr/share/alsa/ucm2/conf.d/qcs6490/QCS6490-Radxa-Dragon-Q6A.conf
  -> ../../Qualcomm/qcs6490/QCS6490-Radxa-Dragon-Q6A/QCS6490-Radxa-Dragon-Q6A.conf   ✅ existe
```

Kernel instalado: `6.18.2-current-qcs6490` (`/usr/lib/modules/`, `/boot/vmlinuz` e `/boot/initrd.img` com os symlinks certos, gerados automaticamente pelo `postinst` do pacote). Tamanho do rootfs agora: ~2,3GB (a maior parte é o `linux-firmware` completo, ~740MB).

## 4.3 Primeiro boot real na placa — funcionou, com dois ajustes

Gravamos a imagem no SSD de testes (`nvme1n1`, via case USB/Thunderbolt) e testamos na Dragon Q6A de verdade, com saída HDMI numa placa de captura. **Resultado: bootou até o prompt de login, pela HDMI.** Kernel, systemd-boot, DTB via firmware, tudo funcionou de primeira.

Dois problemas apareceram:

**1. Sem usuário/senha.** O `debootstrap` não cria usuário nenhum, e nunca configuramos isso — `root` fica com senha trancada (`*` no shadow) por padrão no Ubuntu. Corrigido em [scripts/02b-configure-system.sh](../scripts/02b-configure-system.sh): cria usuário `radxa`/`radxa` com sudo, define hostname (`q6a-server` — o hostname anterior, uma string hex aleatória, vinha do próprio container Docker usado pra rodar o `debootstrap`/chroot, não do sistema em si), e habilita SSH.

**2. `qcom-apm gprsvc: CMD timeout for [...] opcode` no dmesg — o áudio quebrado de novo, numa camada mais baixa.** Essa é a mesma família de bug do §2.2/§3.2, só que mais fundo: os blobs `adsp.mbn`/`cdsp.mbn` que extraímos do install real (vendor, antigo) falam uma versão do protocolo GPR/AudioReach que **não bate** com o driver `q6apm` do kernel mainline 6.18 que estamos usando. O APM do DSP simplesmente para de responder aos comandos GPR. Confirmado por relatos idênticos ("qcom-apm gprsvc: CMD timeout" + "q6apm-dai: Error queuing playback buffer -16") resolvidos exatamente da mesma forma que o `armbian/firmware#129` já tinha feito: **usar os blobs do `linux-firmware` puro, não os extraídos do vendor**.

Ironia: meu passo de "reforçar com o firmware verificado" (§3.2/§4.1) fazia exatamente o oposto do que devia — sobrescrevia a versão certa (que o `apt install linux-firmware` já tinha instalado, como `.zst`) com a versão vendor errada (sem `.zst`, sobrepondo por nome de arquivo diferente, por isso os dois coexistiam sem conflito de pacote).

**Correção aplicada:** removido o passo de reaplicar `artifacts/firmware-qcs6490-dragon-q6a/` por cima em [scripts/lib/provision-kernel-firmware.sh](../scripts/lib/provision-kernel-firmware.sh) e em [scripts/02-install-kernel-firmware.sh](../scripts/02-install-kernel-firmware.sh), reconstruída a imagem e regravada no SSD.

### ⚠️ Atualização: o teste real mostrou que essa hipótese estava ERRADA

Depois de regravar e testar de novo na placa, **o mesmo `qcom-apm gprsvc: CMD timeout for [1001021] opcode` apareceu de novo**, no mesmíssimo instante do boot (~8.16s). Comparei byte a byte o `adsp.mbn` que eu tinha extraído do vendor com o `adsp.mbn.zst` do pacote `linux-firmware` (`cmp`/`md5sum`) — **são idênticos** (`c2af746280ea70f8407f4d813389ae5e` nos dois). Ou seja: nunca houve incompatibilidade de firmware nesse arquivo — minha hipótese (baseada em buscas na web que, percebi depois, ficaram repetindo a mesma narrativa da PR do Armbian sem trazer nada novo) estava errada.

**Causa real ainda não identificada.** O que sabemos até agora:
- Não trava o boot — o sistema sobe normal, HDMI/login funcionam.
- É bem provável que seja um problema genuíno (ainda em aberto) do driver `q6apm` mainline nessa combinação específica de placa+firmware+kernel 6.18 — a comunidade Armbian/Radxa parece estar iterando ativamente nisso ([fórum "HDMI Audio support Fix"](https://forum.armbian.com/topic/57121-latest-armbian-build-hdmi-audio-support-fix/) menciona múltiplos ajustes distintos: UCM, módulo de codec, e até um script rodando `amixer` manualmente pra configurar o roteamento DISPLAY_PORT_RX_0 — nenhum bate exatamente com o nosso sintoma).
- Só vamos conseguir depurar isso de verdade com acesso interativo (SSH) na placa — `dmesg` completo, `cat /sys/class/remoteproc/remoteproc*/state`, `aplay -l`, etc. — em vez de regravar o SSD a cada palpite.

**Prioridade agora:** deixar a rede (Wi-Fi + SSH) funcionando primeiro — é infraestrutura que vamos precisar de qualquer forma pra depurar tudo o resto com mais velocidade. Áudio fica como item em aberto, não bloqueante pra Fase 1.

## 4.4 Áudio funcionando de ponta a ponta (confirmado audível) 🎉

Com SSH funcionando (§4.5), a investigação foi rápida. `aplay -l`/`/proc/asound/cards` já mostravam o card completo (`QCS6490-Radxa-Dragon-Q6A`, com PCMs `MultiMedia1`/`MultiMedia2`), e `remoteproc0`/`remoteproc1` (adsp/cdsp) reportavam `running` — ou seja, **o `CMD timeout` do gprsvc é mesmo só um aviso não-fatal**, não impede o DSP de subir.

Testando `speaker-test -D hw:0,0` direto (bypassando UCM) deu `Playback open error: -22`. Habilitando manualmente os mixers de roteamento (`RX_CODEC_DMA_RX_0 Audio Mixer MultiMedia1`, `HPHL/HPHR Switch`) o open funcionava mas o *write* falhava (`-5, Input/output error`), e o `dmesg` explicava exatamente por quê:

```
MultiMedia1 Playback: ASoC: no backend DAIs enabled for MultiMedia1 Playback,
possibly missing ALSA mixer-based routing or UCM profile
```

A resposta certa não é setar mixers na unha — é usar o **UCM** (que já corrigimos em §3.2/§4.1) de verdade, via `alsaucm`, numa única sessão (senão o estado não persiste entre chamadas):

```bash
alsaucm -c QCS6490-Radxa-Dragon-Q6A set _verb HiFi set _enadev Headphones
# ou: set _enadev HDMI
```

O `HiFi.conf` do perfil (`/usr/share/alsa/ucm2/Qualcomm/qcs6490/QCS6490-Radxa-Dragon-Q6A/HiFi.conf`) faz a sequência completa: os `cset` do verbo + do dispositivo, **mais** os `Include` dos codecs (`wcd938x/HeadphoneEnableSeq.conf`, `qcom-lpass/rx-macro/HeadphoneEnableSeq.conf`) que fazem o power-up real do caminho analógico — é isso que faltava nos testes manuais.

Com isso ativado, `speaker-test -D hw:0,0` (fone P2) e `speaker-test -D hw:0,1` (HDMI/DisplayPort) rodaram sem nenhum erro, e o som saiu audível no fone de verdade (confirmado ao vivo com fone conectado).

**Nota pra Fase 2 (Desktop):** isso funcionou via ativação manual do UCM. Num desktop de verdade, quem faz essa ativação automaticamente quando um app pede pra tocar som é o **PipeWire + WirePlumber** (o backend ALSA/UCM do WirePlumber lê exatamente esse `HiFi.conf`). Não precisamos fazer nada extra além de instalar `pipewire`/`wireplumber` normalmente na Fase 2 — o mesmo UCM que validamos aqui deve funcionar automaticamente lá.

## 4.6b ⚠️ CORREÇÃO: o WiFi onboard funciona nativamente — não precisa de dongle

**A conclusão do §4.6 abaixo estava errada.** Testando sem nenhum dongle USB conectado, o Wi-Fi continuou funcionando normalmente (o usuário reparou, eu tinha assumido — errado — que só funcionava com o dongle plugado). Confirmado via SSH:

```
wlan0 → /sys/devices/.../8c00000.usb/xhci-hcd.1.auto/usb1/1-1/1-1.4
```

Esse caminho bate **exatamente** com o nó `wifi@4` do device-tree (porta 4 do hub USB interno `hub@1`, `compatible="usb1a40,0101"`) que identificamos no §4.6 original — ou seja, existe sim um **módulo Wi-Fi+BT onboard de verdade** nessa placa (provavelmente dentro do Quectel FCU760K), ligado via USB interno, com um chip da família AIC8800 por dentro. **O mesmo driver `aic8800-usb-dkms` que instalamos (achando que era só pro dongle de teste) já serve pro módulo onboard.** Não precisa de dongle USB nenhum.

(Um susto à parte: depois dessa troca, o desktop não conseguia mais pingar a placa por um tempo — era só uma entrada ARP desatualizada no cache do desktop, sem relação nenhuma com a placa; a Q6A conseguia pingar o próprio roteador o tempo todo. `ip neigh flush` resolveu.)

Isso simplifica a Fase 2: nenhum dongle externo é necessário, nem pra Wi-Fi nem pra Bluetooth.

## 4.6 WiFi onboard (WCN6750) — por que não vale a pena perseguir, e Bluetooth (resolvido)

**Nota: a premissa desta seção (de que era necessário um dongle externo) estava errada — ver correção em §4.6b acima. O restante da investigação abaixo (WCN6750 inviável, AIC8800 é o chip real, Bluetooth funciona) continua válido.**

Investigando mais a fundo pra decidir entre consertar o WiFi onboard ou aceitar o dongle USB:

**O nó de device-tree do WiFi onboard está genuinamente incompleto — não é só faltar uma propriedade.** O `qcs6490-radxa-dragon-q6a.dtb` tem a infraestrutura de sinalização `smp2p-wpss` (o canal de IPC entre o AP e o "WLAN Processor Subsystem"), mas **não existe nenhum nó `remoteproc@<endereço>` pro WPSS** — só `remoteproc@3700000` (adsp) e `remoteproc@a300000` (cdsp). Sem esse nó, o kernel não tem como ligar/carregar firmware num WCN6750 via PCIe/remoteproc de jeito nenhum. Escrever esse nó do zero (endereços de registrador, clocks, power-domains corretos) é trabalho de bring-up de kernel referenciando fontes downstream da Qualcomm — múltiplos dias, sem garantia de sucesso.

**Mas o módulo WiFi real dessa placa nem é o WCN6750 via PCIe.** Segundo a documentação da Radxa, o módulo é um **Quectel FCU760K** — que segundo a própria Quectel usa **interface USB 2.0**, não PCIe/SDIO. Isso bate com o que achamos no device-tree: existe um nó `wifi@4` dentro do hub USB interno (`hub@1`, `compatible = "usb1a40,0101"` — o MESMO chip de hub 1a40:0101 que vemos de verdade em `/sys/bus/usb/devices/1-1`), na porta 4 — ao lado das portas 1-3 que vão pras USB-A externas. Ou seja: o "WiFi onboard" dessa placa (quando presente) é só mais um dispositivo USB atrás do mesmo hub interno, não uma via PCIe/remoteproc — o achado do WPSS remoteproc ausente citado acima é real, mas irrelevante pra esse módulo específico (só importaria se fosse WCN6750 puro via PCIe).

O `compatible = "usba69c,8d80"` desse nó `wifi@4` bate com o vendor:product ID exato do nosso dongle AIC8800 de teste — sugerindo que o FCU760K da Quectel provavelmente usa um chip AICSemi por dentro também. Isso não deu pra confirmar 100% se essa unidade específica tem o módulo populado nessa posição (só inspeção visual da placa resolve com certeza) — mas mesmo que tenha, seria o mesmo chip/driver que já validamos funcionando via o dongle externo.

**Decisão:** adotar o **AIC8800 via dongle USB** como a solução de WiFi+Bluetooth oficial do projeto — é exatamente a mesma abordagem que o Armbian usa oficialmente pra essa placa (`enable_extension "radxa-aic8800" AIC8800_TYPE="usb"`), já está funcionando (§4.3), e é o mesmo chip que a própria placa usaria "onboard" se o módulo estivesse populado.

**Bluetooth: já vem de graça no mesmo dongle** (é um chip combo WiFi+BT). O driver `aic_btusb` já tinha sido compilado junto pelo DKMS (§4.3) — só faltava o `bluez` (userspace) instalado. Testado ao vivo por SSH: `bluetoothctl show` mostra o controller ativo (`Powered: yes`), `rfkill list` sem bloqueio. Adicionado `bluez` + `rfkill` em [scripts/lib/inner-install-wifi-audio-tools.sh](../scripts/lib/inner-install-wifi-audio-tools.sh) pra vir de fábrica na imagem.

## 4.5 SSH funcionando — muito mais rápido a partir daqui

Conseguimos rede via **dongle USB Wi-Fi AIC8800** (o Wi-Fi onboard/WCN6750 não está completo no device-tree mainline que usamos, ver §4.3) + driver DKMS (§ anterior). Com IP na mão, geramos uma chave SSH dedicada (`~/.ssh/id_ed25519_q6a`, alias `q6a` no `~/.ssh/config` do desktop) — toda a investigação de áudio acima foi feita via SSH direto do terminal, sem precisar mais de teclado+captura de vídeo pra cada comando.

## 4.7 Sobre o kernel ser 6.18 e não 7.x

Voltando num ponto que incomoda (com razão): o Ubuntu 26.04 "de fábrica" usa kernel **7.0** (`linux-image-generic 7.0.0-31.31` — confirmado rodando neste próprio desktop). Estamos no **6.18.2** de propósito, não por limitação — é o branch `current` que o Armbian mantém pra essa placa (`radxa/kernel.git`, branch `linux-6.18.2`), com HDMI/áudio já resolvidos e agora validados na prática (§4.4).

O board config do Armbian pra essa placa também oferece um branch **`edge` = kernel 7.2.3** (mais NOVO que o próprio 7.0 do Ubuntu, não mais velho — é a linha de ponta, não LTS). Ou seja, a escolha não é "6.18 vs 7.0 do Ubuntu" — é "6.18 testado/estável nessa placa" vs "7.2 mais novo ainda, porém menos testado nessa placa especificamente" (`KERNEL_TEST_TARGET="current,edge"` no board config indica que os dois são testados pelo Armbian, mas `current` é o default/recomendado).

**Recomendação:** seguir no 6.18.2 pra fechar a Fase 2 (Desktop/GNOME) com a base já validada (HDMI, áudio, Wi-Fi/BT, systemd-boot — tudo testado nesse kernel). Migrar pra `edge` (7.2) depois é reproduzível: é só trocar `BRANCH=current` por `BRANCH=edge` no `./compile.sh kernel BOARD=radxa-dragon-q6a` e refazer os passos 02/02b/02c/03 — mas cada peça (firmware, UCM, driver aic8800 via DKMS) precisaria ser revalidada nesse kernel novo, já que a versão exata do kernel importa pra compatibilidade de ABI (foi exatamente esse tipo de mismatch, entre firmware e driver, que nos mordeu em §4.1/§4.3 — só que lá era firmware vendor vs. kernel mainline; trocar de branch dentro do mainline é mais seguro, mas não é zero-risco).

## 4.8 GPU com aceleração real confirmada

Depois do fix do initramfs (§ commit "Inclui firmware da GPU/DPU no initramfs"), regravamos e testamos de novo. `dmesg` confirma:

```
[drm:adreno_request_fw] loaded qcom/a660_sqe.fw from new location
[drm:adreno_request_fw] loaded qcom/a660_gmu.bin from new location
msm_dpu ... [drm] fb0: msmdrmfb frame buffer device
```

Sem erro nenhum. `/dev/dri/card1` + `renderD128` presentes — a GPU tem node de renderização de verdade disponível (Mesa/Vulkan vão conseguir usar). Antes desse fix, é bem provável que estivéssemos rodando num framebuffer simples/genérico, sem aceleração real — o que teria sido um problema sério pra Fase 2 (GNOME/Mutter dependem de aceleração de GPU pra compositing).

Reconectamos por Wi-Fi + SSH sem problema (perfil salvo do NetworkManager reconectou sozinho no boot), Bluetooth continua ativo. **Fase 1 (Server) está sólida e completa.**

## 4.9 Chave SSH de desenvolvimento (⚠️ remover antes da imagem definitiva)

Toda regravação do SSD perde a autorização da chave SSH (ela só era aplicada ao sistema rodando via `ssh-copy-id`, nunca ficava dentro da imagem) — repetir isso a cada ciclo de build+flash+teste ficou chato. Adicionado [scripts/02e-add-dev-sshkey.sh](../scripts/02e-add-dev-sshkey.sh), que autoriza a chave deste desktop (`~/.ssh/id_ed25519_q6a.pub`) direto no rootfs, de fábrica.

**Isso é só para esta fase de desenvolvimento.** Antes de gerar a imagem "Server" definitiva — e obrigatoriamente antes de migrar pra Fase 2 (Desktop) — rodar [scripts/02f-remove-dev-sshkey.sh](../scripts/02f-remove-dev-sshkey.sh) pra tirar essa chave e refazer a montagem (`03-assemble-image.sh`) sem ela. Combinado com o usuário.

## 4.10 Boot silencioso (`quiet`)

Deixamos o boot verboso de propósito enquanto validávamos a imagem — mas isso não é a experiência final aceitável. As mensagens que apareciam no login (`aic_load_fw ... failed with error -1`, `CAUTION: USING PERMISSIVE CUSTOM REGULATORY RULES`, `qcom-apm gprsvc: CMD timeout`) são todas inofensivas (já confirmamos: WiFi, Bluetooth e áudio funcionam apesar delas), mas não devem aparecer numa imagem "pronta".

Adicionado `quiet loglevel=0` na linha de boot ([scripts/lib/provision-partitions.sh](../scripts/lib/provision-partitions.sh)) e removido o `earlycon` (só era útil pra depuração bem cedo no boot). Isso silencia o console — as mensagens continuam 100% disponíveis via `journalctl -b` / `dmesg` depois de logar, só não aparecem mais na tela por padrão.

## 4.11 Fórum da Radxa: confirma que kernel 6.18 é a escolha certa (não é placebo)

Pesquisamos no [fórum oficial da Radxa, categoria Dragon Q6A](https://forum.radxa.com/c/dragon/q6a/71) (cuidado pra não confundir com Q8A, placa diferente) atrás de validação externa sobre a escolha do kernel 6.18 e pistas sobre o `CMD timeout`.

**Kernel 7.0 quebra o HDMI nessa placa exata — confirmado, sem fix.** Duas threads documentam isso: ["Latest Q6A update to Linux 7.0 - no HDMI"](https://forum.radxa.com/t/latest-q6a-update-to-linux-7-0-no-hdmi/31288) e ["Linux 7.0 HDMI not working"](https://forum.radxa.com/t/linux-7-0-hdmi-not-working/31304). A tela fica preta assim que o driver MSM DisplayPort assume, com `[drm:msm_dp_aux_isr] *ERROR* Unexpected DP AUX IRQ 0x00000008 when not busy`. **Não é problema de device-tree** — usar o DTB do 6.18 com o kernel 7.0 reproduz o mesmo travamento. Sem fix conhecido até a data da thread.

**A própria Radxa recomenda oficialmente o kernel 6.18, não o 7.x.** Na thread ["Radxa Dragon Q6A firmware snapshot"](https://forum.radxa.com/t/radxa-dragon-q6a-firmware-snapshot/28886), um desenvolvedor da Radxa (`strongtz`) confirma a configuração estável recomendada: firmware 260120, RadxaOS rsdk-r1+, **"Kernel: 6.18 preferred for full feature support"**. Ou seja: a escolha que fizemos no §3 não foi um atalho nem um placebo — é exatamente o que o fabricante da placa recomenda oficialmente, pelo mesmo motivo que descobrimos por conta própria (7.0 quebra HDMI). O branch `edge` (7.2) do Armbian pode ou não ter esse bug corrigido — não testamos, e a comunidade também não confirma pro Q6A especificamente ainda.

**Pista nova e promissora pro `CMD timeout`:** a thread ["LPAIF/MI2S registers locked by Qualcomm TrustZone"](https://forum.radxa.com/t/dragon-q6a-lpaif-mi2s-registers-locked-by-qualcomm-trustzone-no-direct-low-latency-audio-access-possible/30592) revela que existe uma tela de **setup de BIOS/UEFI** nessa placa com opções **"Hypervisor Override"** e **"ADSP firmware preload"** (desabilitada, permite acesso direto do CPU ao hardware de áudio). Isso não confirma diretamente o `gprsvc CMD timeout` (a thread não menciona isso especificamente), mas sugere uma hipótese nova: se o firmware do ADSP for pré-carregado pelo próprio firmware/BIOS antes do Linux iniciar, nosso kernel pode estar tentando falar um "dialeto" de GPR que a versão pré-carregada não entende totalmente nesse opcode específico. Vale investigar entrar nesse menu de BIOS (ainda não sabemos a tecla de atalho) e testar com "ADSP firmware preload" desabilitado.

**Não achamos nada no fórum sobre os avisos `aic_load_fw ... failed with error -1` / `CAUTION: PERMISSIVE REGULATORY`** — parecem ser só verbosidade normal do driver aic8800 mesmo, sem relato de problema real associado.

## 6. Fase 2 — Desktop (GNOME)

**Requisito do usuário:** instalação "limpa" — só o básico de sistema (GNOME Shell, GDM, Configurações, Arquivos), **sem** suíte de escritório nem apps extras. Pacote certo pra isso: `ubuntu-desktop-minimal` (não `ubuntu-desktop`, que traz LibreOffice/Thunderbird/jogos). O usuário adiciona o que precisar depois.

Base: Server já validado (§4, checklist completo em §5) — boot, HDMI com GPU acelerada de verdade, Wi-Fi+Bluetooth onboard nativos, SSH, áudio, auto-resize de partição no primeiro boot.

## 5. Próximos passos (Fase 1 — Server)

1. ✅ `debootstrap` do rootfs Ubuntu 26.04 "resolute" arm64 puro — [scripts/01-build-rootfs.sh](../scripts/01-build-rootfs.sh).
2. ✅ Kernel + firmware + fix de áudio instalados e verificados — §4.1, [scripts/02-install-kernel-firmware.sh](../scripts/02-install-kernel-firmware.sh).
3. ✅ Imagem montada e comprimida (sem loop device) — §4.2, [scripts/03-assemble-image.sh](../scripts/03-assemble-image.sh).
4. ✅ Gravado num NVMe de testes e testado na Q6A de verdade: **boot ok, HDMI com GPU acelerada ok, login ok, Wi-Fi+Bluetooth onboard (nativo, sem dongle — §4.6b) + SSH ok, áudio ok (fone e HDMI, confirmado audível)** — §4.3–§4.8.
5. ✅ Áudio funciona via ativação manual do UCM.
6. ✅ **`apt update && apt upgrade` testado no Server, no hardware real — SEM quebrar o HDMI** (ver §5.1 abaixo). Era exatamente o problema original da imagem stock da Radxa (§2.1) que motivou o projeto inteiro.
7. ✅ Chave SSH de dev (§4.9) removida do rootfs definitivo.
8. ✅ Ferramentas de build (gcc/dkms/headers) removidas do rootfs definitivo (§ limpeza pós-driver aic8800).
9. Próximo grande passo, feito: **Fase 2** — instalar `ubuntu-desktop-minimal` + GNOME por cima do Server já validado.

## 7. Imagens finais (sem chave de dev)

Com Server e Desktop validados no hardware real (boot, HDMI com GPU acelerada, Wi-Fi+Bluetooth onboard, áudio via UCM, auto-resize no primeiro boot, `apt upgrade` resiliente), a chave SSH de desenvolvimento (§4.9) foi removida dos dois rootfs (`scripts/02f-remove-dev-sshkey.sh` no Desktop, equivalente manual no snapshot do Server) e as imagens definitivas foram montadas:

- **Server:** `output/radxa-dragon-q6a_resolute_server_final.img.xz` (a partir de `output/rootfs-server-snapshot`, kernel 6.18.2, sem GNOME).
- **Desktop:** `output/radxa-dragon-q6a_resolute_desktop_final.img.xz` (a partir de `output/rootfs`, kernel 6.18.2 + `ubuntu-desktop-minimal`).

⚠️ Sem a chave de dev, acesso remoto às imagens finais passa a exigir a senha do usuário `radxa` (login padrão: `radxa`/`radxa`, trocar no primeiro uso) — não há mais backdoor de SSH pra debug.

**Limitação documentada nesta fase, depois corrigida (ver §9):** áudio no Desktop não funcionava (§6.1) — no Server funcionava normalmente. Entrada duplicada cosmética no menu do systemd-boot depois de um `apt upgrade` (§5.1) — não investigada a fundo, não afeta o funcionamento.

## 5.1 `apt upgrade` no Server — não quebra o HDMI (ao contrário da imagem original) 🎉

Teste feito pelo usuário direto na placa: `sudo apt update && sudo apt upgrade -y` no Server (kernel 6.18.2). Atualizou uma quantidade grande de pacotes normalmente. Depois de reiniciar, o menu do systemd-boot mostrou **duas entradas** ("Ubuntu 26.04" e "Ubuntu 26.04.1") — mas escolhendo qualquer uma das duas, o sistema sobe normalmente e se identifica como 26.04.1. Sem quebra de HDMI, sem quebra de nada — **exatamente o comportamento que a imagem stock da Radxa NÃO tinha** (§2.1, a causa raiz original que motivou todo esse projeto).

Hipótese pra entrada duplicada (cosmético, não bloqueante): como nosso kernel é instalado via `.deb` local (não vem de nenhum repositório apt), o `apt upgrade` não deveria tocar nele — a entrada nova provavelmente veio de algum hook de `kernel-install`/`linux-base` disparado por outro pacote atualizado (ex.: `base-files`, que é o que normalmente carrega a string de versão do Ubuntu de "26.04" pra "26.04.1" num point release), gerando uma entrada adicional no `/boot/loader/entries/` sem remover a antiga. Não investigado a fundo ainda — não afeta o funcionamento, só polui o menu de boot. Vale uma limpeza (remover a entrada órfã, ou um script que rode `bootctl cleanup`/remova entradas duplicadas) antes da imagem final, mas não é bloqueante.

**Ainda não testado:** o mesmo `apt upgrade` no Desktop (GNOME) — vale fazer o mesmo teste lá antes de considerar as imagens definitivamente prontas.

## 4.2 Imagem montada (sem loop device)

**Problema encontrado:** neste ambiente (sandboxed), criar nós de dispositivo de partição num loop device falha de forma inconsistente — tanto `-P` + `partprobe`/`partx` (silenciosamente não recriam os nós) quanto múltiplos loop devices simultâneos via `--offset`/`--sizelimit` (o 3º attach falha com "No such file or directory", mesmo com `--privileged`). Provável restrição do próprio sandbox do ambiente, não do kernel.

**Solução:** eliminar loop device do processo de montagem por completo:
- `sgdisk` particiona o arquivo `.img` bruto diretamente (não precisa de loop device pra isso).
- Partição `rootfs` (ext4): `mkfs.ext4 -d output/rootfs -U <uuid>` — popula o filesystem direto do diretório, sem montar nada.
- Partições `config`/`efi` (FAT16/32): `mtools` (`mcopy`) escreve os arquivos direto na imagem da partição, sem montar nada.
- Cada partição vira um arquivo separado, depois `dd ... seek=<offset/1MiB> conv=notrunc` encaixa cada uma no lugar certo dentro da imagem final (todos os offsets caem em múltiplos exatos de 1MiB, graças ao alinhamento padrão do `sgdisk` + nossos tamanhos redondos).
- UUIDs (rootfs ext4 e volume ID das FAT) são pré-gerados (`uuidgen`/aleatório) *antes* de criar os filesystems, pra poderem ser usados tanto no `/etc/fstab` quanto na entrada BLS do systemd-boot sem depender de montar nada primeiro.
- O binário do systemd-boot (`systemd-bootaa64.efi`) e o conteúdo da ESP (`EFI/BOOT/`, `EFI/systemd/`, `loader/`, kernel+initrd) são montados como um diretório comum antes de virar imagem FAT — sem precisar rodar `bootctl install` (que exigiria uma ESP de verdade montada); construímos a estrutura manualmente, replicando exatamente o que vimos no hardware real (§3.1).

Verificado montando cada partição (uma de cada vez, via loop, só para checagem) na imagem final: `/etc/os-release` = Ubuntu 26.04 Resolute, `/etc/fstab` com os UUIDs certos, kernel `6.18.2-current-qcs6490`, symlink de áudio resolvendo, firmware da Q6A no lugar, e a ESP com a estrutura idêntica à do hardware real (`EFI/BOOT/BOOTAA64.EFI`, `loader/entries/ubuntu-*.conf`, `ubuntu/<kver>/{vmlinuz,initrd.img}`).

Resultado: [`output/radxa-dragon-q6a_resolute_server_dev.img.xz`](../output/) — 8GB raw → **1,71GB comprimido**.

## 6.1 Bug de áudio específico do Desktop: SoundWire/WCD938x nunca enumera

**Sintoma:** com `ubuntu-desktop-minimal` instalado e ativo, `aplay -l` mostra "no soundcards found" — nenhuma placa de som aparece, nem HDMI nem fone. `wpctl status`/`pactl` idem, vazio.

**Isolamento (metodologia):** antes de instalar o Desktop, foi feito um snapshot completo do rootfs Server já validado (`output/rootfs-server-snapshot`). Construída uma imagem de teste a partir desse snapshot (rootfs idêntico, MESMO kernel 6.18.2, MESMO firmware) — áudio funcionou perfeitamente (`card 0: QCS6490RadxaDra...` apareceu, som audível). Ou seja: **o bug é causado por algo que o Desktop instala/ativa**, não pelo kernel/firmware em si.

**Causa raiz encontrada:** `/sys/bus/soundwire/devices/` fica **completamente vazio** com o Desktop ativo — o barramento SoundWire nunca enumera o codec WCD938x. `dmesg` mostra:
```
platform 3210000.soundwire / 3230000.soundwire: deferred probe pending: qcom-soundwire: unable to get iface clock
platform sound: deferred probe pending: snd-sc8280xp: WCD Playback: codec dai not found
```
Isso bate com um padrão de bug conhecido do upstream: uma condição de corrida na inicialização SoundWire do driver `wcd938x`, onde o lado RX tenta configurar o micbias via regmap do TX antes do TX terminar de enumerar ("ASoC: codecs: wcd938x: fix soundwire initialisation race", LKML, commit `6f49256897083848ce9a59651f6b53fc80462397`, ~2023). Nosso kernel (6.18.2, 2026) é posterior a esse fix — ou é uma corrida diferente/relacionada não coberta por aquele patch, ou o fork da Radxa não tem o fix.

Tentativas que NÃO resolveram:
- Forçar reprobe manual (`echo sound > /sys/bus/platform/drivers/snd-sc8280xp/bind`) → retorna EAGAIN (continua deferred).
- Desabilitar/reabilitar "ADSP/CDSP firmware preload" na BIOS/UEFI (Hypervisor Settings) → sem efeito; usuário já tinha revertido pra Enabled (padrão) num teste anterior pro bug do `qcom-apm gprsvc CMD timeout`, que é um problema separado.
- `systemd-detect-virt` confirma `none` — hardware real, não é detecção de VM causando o problema.

**Decisão do usuário:** testar o kernel **edge** (7.2.3, mainline `git.kernel.org` tag `v7.2.3`, via `./compile.sh kernel BOARD=radxa-dragon-q6a BRANCH=edge` do Armbian) como próxima tentativa — mesmo sabendo do risco confirmado (§4.11) de que kernel 7.x tem uma regressão de HDMI relatada no fórum da Radxa pra essa placa exata. Antes da troca, foi tirado um snapshot de segurança do rootfs Desktop atual (kernel 6.18.2 + GNOME + todos os fixes): `output/rootfs-desktop-kernel618-snapshot`.

### Troca de kernel: current (6.18.2) → edge (7.2.3) — [scripts/05-switch-kernel-edge.sh](../scripts/05-switch-kernel-edge.sh)

Processo: purga `linux-image-current-qcs6490`/`linux-dtb-current-qcs6490`, instala os `.deb` do kernel edge, reconstrói o driver `aic8800-usb-dkms` (WiFi+BT) contra os headers novos, roda `update-initramfs -u -k all` (o hook `zz-qcs6490-firmware` já estava em `/etc/initramfs-tools/hooks`, não precisou recriar), e limpa as ferramentas de build de novo (mesmo cuidado do §5.4 de copiar os `.ko` pra fora do controle do dkms antes de purgar).

**Dois problemas encontrados e corrigidos nessa troca:**

1. **Purge do kernel antigo não teve efeito na primeira tentativa** — `apt-get purge -y linux-image-current-qcs6490 ...` rodou sem erro mas `dpkg -l` continuou mostrando o pacote instalado depois. Rodado manualmente uma segunda vez, funcionou normalmente (motivo exato não identificado — suspeita de alguma disputa de lock/trigger do dpkg durante o passo anterior de instalação do kernel edge). Efeito colateral: como o kernel antigo não tinha sido removido, o script de limpeza calculou o `KVER` errado (`ls -d */ | head -n1` pegou "6.18.2..." em vez de "7.2.3-edge..." por ordem alfabética) e tentou copiar `.ko` de um diretório que já não existia (o 6.18.2 já tinha sido limpo na Fase 1). Corrigido com um script de correção pontual ([scripts/lib/inner-switch-kernel-edge-fixup.sh](../scripts/lib/inner-switch-kernel-edge-fixup.sh)) que remove os restos do kernel antigo, confirma que só sobrou um `KVER` (com `[ "$KVER" = "7.2.3-edge-qcs6490" ] || exit 1` como trava), e só então termina a reconstrução do driver + limpeza.

2. **⚠️ Purgar `binutils`/`binutils-aarch64-linux-gnu` derrubou o Desktop inteiro.** O pacote `crash` (ferramenta de análise de kernel dump, instalado automaticamente como Recommends de algum pacote do kernel) tem `Depends: binutils` direto. Ao purgar `binutils` (parte da lista de "ferramentas de build" que também usamos na Fase 1, onde funcionou sem problema porque o Desktop ainda não existia), o apt cascateou: `crash` → `makedumpfile` → cadeia que o `ubuntu-desktop-minimal` também dependia, e o apt decidiu remover `ubuntu-desktop-minimal` + `gdm3` + `x11-xserver-utils` inteiros junto, silenciosamente (dentro de um `apt-get purge -y ... || true` cujo log só foi inspecionado depois). Corrigido reinstalando `ubuntu-desktop-minimal` (recompôs gdm3 e tudo mais) e remascarando `tpm2.target`. **Lição registrada:** ao limpar ferramentas de build num rootfs que já tem o Desktop instalado, **não incluir `binutils`/`binutils-*` na lista de purge** — o ganho de espaço é pequeno (poucos MB) comparado ao risco.

Resultado após as correções: rootfs com um único kernel (`7.2.3-edge-qcs6490`), driver aic8800 reconstruído e realocado pra fora do dkms, initramfs regenerado, `ubuntu-desktop-minimal`+`gdm3` de volta, `tpm2.target` mascarado, ferramentas de build limpas — pronto pra montar a imagem e testar na placa.

**Próximo passo obrigatório ao testar:** verificar HDMI **antes de qualquer outra coisa**, já que essa é a regressão conhecida e o motivo do risco assumido. Só depois, testar se o SoundWire/áudio realmente foi corrigido.

### Resultado do teste no hardware real: kernel edge REJEITADO

Gravado e testado na Q6A de verdade. **HDMI quebrou exatamente como previsto** — imagem do boot do Ubuntu totalmente distorcida/inclinada (corrupção visual clássica de timing incorreto no controlador de vídeo), confirmando ao vivo o que o fórum da Radxa já relatava. WiFi e Bluetooth continuaram funcionando normalmente (deu pra confirmar via SSH mesmo com o vídeo quebrado).

Com acesso SSH, foi possível investigar mais e checar o áudio antes de decidir reverter:

- **Causa provável do HDMI quebrado:** `dmesg` mostra o próprio driver avisando `[drm:programmable_fetch_get_num_lines] low vbp+vfp may lead to perf issues in some cases` — um aviso sobre os parâmetros de timing (back porch/front porch) do controlador DPU. Essa placa faz HDMI através de uma ponte DisplayPort→HDMI (`ae90000.displayport-controller` + `/hdmi-bridge` no device-tree, com um "dependency cycle" entre o PHY combo USB/DP e a ponte) — uma área do driver (`msm_dp`/bridge) que teve bastante refatoração entre 6.18 e o mainline 7.2.3. Consertar isso direito exigiria portar patches específicos de link-training/timing do driver de bridge — fora do escopo razoável deste projeto, e o próprio mantenedor da Radxa já tinha avisado pra não usar kernel 7.x nessa placa (§4.11).
- **Áudio/SoundWire: melhorou, mas não resolveu.** Pela primeira vez, `/sys/bus/soundwire/devices/` deixou de estar vazio — o barramento passou a enumerar o codec WCD938x (`sdw:2:0:0217:010d:00:4`, `sdw:3:0:0217:010d:00:3` apareceram). Mas surgiu um erro novo: `qcom-soundwire: din-ports (0) mismatch with controller (1)` / `dout-ports (5) mismatch with controller (6)` — incompatibilidade entre o número de portas que o codec espera e o que o controlador oferece nessa versão do driver. Resultado prático: `aplay -l` continua sem mostrar nenhuma placa de som.

**Veredito: kernel 7.2.3 perde nos dois critérios — não resolve o áudio E quebra o HDMI.** Não vale a pena seguir por essa linha. `output/rootfs` foi revertido pro snapshot `rootfs-desktop-kernel618-snapshot` (kernel 6.18.2, Desktop completo, todos os fixes da Fase 1+2) — a tentativa com kernel edge fica preservada em `output/rootfs-failed-edge-kernel-desktop` só de referência. Nova imagem montada: `output/radxa-dragon-q6a_resolute_desktop_dev.img.xz`.

**Conclusão sobre o áudio no Desktop:** fica registrado como **limitação conhecida, não resolvida** — bug real de corrida na inicialização do SoundWire/WCD938x (ver acima), presente tanto no kernel 6.18.2 quanto (de forma diferente) no 7.2.3. Não é algo que dá pra resolver só trocando de branch de kernel; precisaria de um patch específico no driver `wcd938x`/`qcom-soundwire`, que está fora do escopo atual. O Server (sem Desktop) não tem esse problema.

## 8. Ronda de polimento pós-teste real: hostname, boot duplicado, machine-id, Firefox, idioma, App Center

Depois de testar as imagens finais (§7) no hardware de verdade, o usuário levantou uma lista de ajustes. Investigado e resolvido item a item:

**8.1 Hostname do Desktop errado (`q6a-server`).** Causa: o Desktop é construído *em cima* do rootfs do Server já configurado (que grava `q6a-server` fixo via `scripts/02b-configure-system.sh`) — nunca reexecutávamos essa etapa com nome diferente. Corrigido com [scripts/07a-fix-desktop-hostname.sh](../scripts/07a-fix-desktop-hostname.sh) (só Desktop).

**8.2 Entrada duplicada no menu do systemd-boot — causa raiz encontrada.** Inspecionando a ESP ao vivo (`/boot/efi/loader/entries/`, montada em `/boot/efi` conforme `/etc/fstab` — não em `/boot`), apareceram duas entradas pro mesmo kernel:
```
ubuntu-6.18.2-current-qcs6490.conf                          → "Ubuntu 26.04 LTS (Resolute Raccoon)"  (a nossa, escrita em provision-partitions.sh)
<machine-id>-6.18.2-current-qcs6490.conf                    → "Ubuntu 26.04.1 LTS"                    (gerada automaticamente)
```
A segunda traz o comentário `# File created by /usr/lib/kernel/install.d/90-loaderentry.install (systemd 259.5)` — é o **`kernel-install` do próprio systemd** (via `systemd-boot-tools`, que já vem instalado) criando sua entrada padrão (nome baseado no `machine-id`) sempre que uma trigger do dpkg dispara a rotina (acontece normalmente num `apt upgrade`, quando `/usr/lib/modules/<kver>` é tocado). Como o nosso arquivo não segue esse padrão de nome, o `kernel-install` não o reconhece e cria o dele em paralelo. `grub-efi-arm64` também está instalado no sistema, mas confirmado inofensivo aqui (seu hook só age se `/boot/grub/grub.cfg` existir, o que não é o nosso caso).

Solução implementada ([scripts/lib/inner-install-bootentry-dedupe.sh](../scripts/lib/inner-install-bootentry-dedupe.sh) + [scripts/06b-install-bootentry-dedupe.sh](../scripts/06b-install-bootentry-dedupe.sh)): mantém nossa entrada (necessária pro primeiro boot funcionar) e instala um par de unidades systemd — `q6a-dedupe-boot-entry.path` (observa mudanças em `/boot/efi/loader/entries`) + `.service` (oneshot, também habilitado em `multi-user.target` pra rodar 1x por boot) — que detecta quando o `kernel-install` cria a entrada oficial pro nosso kernel (nome `<32 hex>-<kver>.conf`) e remove a nossa, sobrando só uma. Testado offline (simulação local do diretório de entradas): detecta, remove, é idempotente, ignora entradas de outros kernels.

**8.3 Bug relacionado, mais sério, encontrado de bônus: `machine-id` fixo e compartilhado.** Ao investigar o item acima, percebemos que o ID da entrada duplicada (`9b9d4295...`) era **exatamente o mesmo `/etc/machine-id`** presente no nosso rootfs — ou seja, o pacote `systemd` gera um machine-id de verdade durante o `apt-get install` dentro do chroot (via `systemd-machine-id-setup` no postinst), e como nunca zeramos isso depois, **todo aparelho gravado com a mesma imagem saía com a mesma identidade de máquina** (afeta D-Bus, journal, e qualquer coisa que use isso como "impressão digital" do aparelho). Corrigido com [scripts/08-clear-machine-id.sh](../scripts/08-clear-machine-id.sh) — zera o arquivo (0 bytes, convenção padrão do systemd pra imagens-molde) como o ÚLTIMO passo do build, imediatamente antes de `03-assemble-image.sh`; cada aparelho gera o seu próprio no primeiro boot real.

**8.4 Sem navegador — Firefox nativo via repo oficial da Mozilla.** O usuário tinha instalado o Firefox manualmente pra testar, e isso confirmou uma suspeita: o "Firefox" padrão do Ubuntu moderno é só um pacote de transição que puxa o **snapd inteiro** + Firefox via snap (confirmado: `snap list` mostrou `firefox`, `snapd`, `core24`, `gnome-46-2404`, `gtk-common-themes`, `mesa-2404`, `bare` todos instalados de uma vez). Em vez disso, [scripts/lib/inner-install-firefox.sh](../scripts/lib/inner-install-firefox.sh) instala o `.deb` nativo arm64 direto do repositório oficial da Mozilla (`packages.mozilla.org`, chave verificada contra o fingerprint oficial `35BAA0B33E9EB396F59CA838C0BA5CE6DC6315A3`, com pin de prioridade 1000 pra nunca perder pro pacote de transição da Ubuntu) — sem snap, sem snapd.

**8.5 Idioma: sistema não tinha NENHUM locale gerado.** `/etc/default/locale` estava vazio (nem C.UTF-8 de verdade) — o "inglês" que aparecia era só o fallback cru do locale POSIX, não um `en_US.UTF-8` de verdade. [scripts/06a-fix-locale.sh](../scripts/06a-fix-locale.sh) gera e configura `en_US.UTF-8` como padrão (Server e Desktop; inglês escolhido como padrão do release público — usuários pt-BR podem trocar depois).

**8.6 "Centro de Aplicativos" mencionado na mensagem de boas-vindas, mas ausente.** O `gnome-initial-setup` (instalado) usa o texto padrão da Ubuntu, que menciona um App Center — mas o "App Center" atual da Ubuntu é distribuído como **snap**, o que reintroduziria o mesmo peso que acabamos de evitar no Firefox. [scripts/07c-install-gnome-software.sh](../scripts/07c-install-gnome-software.sh) instala o `gnome-software` clássico (`.deb` nativo, ~13MB, sem snapd) como alternativa — cobre a necessidade real (uma forma gráfica de instalar software) sem reintroduzir a dependência.

**8.7 GPU "genérica" no app Recursos — falso alarme.** Confirmado via `/sys/class/drm/card1/device/uevent`: `DRIVER=msm_dpu`, `qcom,sc7280-dpu` — driver real, vinculado e funcionando. O app GNOME "Recursos" só não tem essa GPU embarcada Qualcomm cadastrada no banco de nomes bonitos dele; não é falha de driver.

**8.8 Baseline atualizado pra Ubuntu 26.04.1 LTS.** [scripts/lib/inner-apt-upgrade.sh](../scripts/lib/inner-apt-upgrade.sh) + [scripts/06c-apt-upgrade.sh](../scripts/06c-apt-upgrade.sh) rodam `apt update && apt upgrade` como parte do build — mas só DEPOIS do item 8.2 (serviço de deduplicação) já estar instalado, senão herdaríamos a entrada duplicada de cara. Confirmado via `/etc/os-release`: `PRETTY_NAME="Ubuntu 26.04.1 LTS"` nos dois rootfs.

**8.9 Considerado e descartado: repositório apt oficial da Radxa (`rsetup`).** Testado diretamente contra a infraestrutura real (`radxa-repo.github.io`): `bookworm/dists/rockchip-bookworm/Release` → 200 OK (repo real, funciona pra Rockchip/Debian), mas `bookworm/dists/qcom-bookworm/Release` e `resolute/dists/{qcom,radxa}-resolute/Release` → 404. **Não existe conteúdo publicado pra chips Qualcomm nem pra Ubuntu 26.04 ainda.** Alternativa investigada (`.deb` avulso do `radxa-pkg/rsetup` nas releases do GitHub) também descartada por ora: o pacote depende de `u-boot-menu` (irrelevante e potencialmente confuso no nosso sistema, que usa systemd-boot, não U-Boot — o tipo de fonte de confusão que acabamos de resolver no item 8.2) e de `librtui` (mais uma dependência fora dos repositórios padrão, exigindo outro `.deb` avulso). Custo/benefício não favorável por enquanto — não implementado.

Depois de tudo isso, as imagens finais foram remontadas: `output/radxa-dragon-q6a_resolute_server_final.img.xz` e `output/radxa-dragon-q6a_resolute_desktop_final.img.xz`, e os arquivos de release (partes ≤1,5GB + SHA256SUMS) em `output/release/` foram regenerados.

## 9. Áudio do Desktop: causa raiz real encontrada e corrigida (a hipótese do §6.1 estava errada)

Depois que o usuário confirmou o áudio funcionando de fato no hardware real (Server e, na época, achávamos que Desktop era um caso perdido), investigamos o Desktop de novo, ao vivo, direto no sistema rodando (`q6a-desktop`) — desta vez sem trocar de kernel, só inspecionando o que realmente estava (ou não) carregado.

**O que o §6.1/§6.2 tinham como hipótese:** uma condição de corrida real no upstream do driver `wcd938x` (RX configurando micbias via regmap do TX antes do TX terminar de enumerar), não corrigida nem no kernel 6.18.2 nem no 7.2.3 testado depois. Essa hipótese levou à decisão de documentar como limitação conhecida e seguir em frente.

**O que era de verdade:** muito mais simples, e nada a ver com corrida de driver. `lsmod` no sistema ao vivo mostrou que `snd_soc_sc8280xp` (o "machine driver" que registra o card ALSA) estava carregado, mas nenhum destes estava:

- `soundwire-qcom` (o controlador SoundWire da Qualcomm em si — só o `soundwire_bus`, o *core* genérico, estava carregado)
- `lpasscc-sc7280` / `lpasscorecc-sc7280` (clocks do LPASS)
- `snd-soc-lpass-rx-macro` / `tx-macro` / `wsa-macro` / `va-macro` (as "macros" digitais do codec, que fornecem o clock `iface` que o controlador SoundWire pede)
- `snd-soc-wcd938x` / `snd-soc-wcd-common` / `snd-soc-wcd-classh` / `snd-soc-wcd-mbhc` (o codec WCD938x propriamente dito — só o `snd-soc-wcd938x-sdw`, o "encaixe" SoundWire dele, tinha sido autocarregado pelo modalias `sdw:`)

`dmesg` confirmava, em cascata:
```
platform sound: deferred probe pending: snd-sc8280xp: WCD Playback: codec dai not found
```
E, olhando `/sys/kernel/debug/devices_deferred` depois de carregar o controlador manualmente:
```
3210000.soundwire   qcom-soundwire: unable to get iface clock
```
O clock `iface` do controlador SoundWire vem, pelo device-tree (`clocks = <&codec_3200000>`, resolvido via `phandle`), do nó `codec@3200000` (`qcom,sc7280-lpass-rx-macro`) — ou seja, sem o driver da macro RX carregado, o controlador SoundWire nem consegue pedir seu próprio clock, e desiste (deferred probe) antes mesmo de tentar falar com o barramento.

**Confirmado ao vivo, passo a passo, sem reiniciar:** carregando manualmente, na ordem `lpasscc-sc7280` → `lpasscorecc-sc7280` → as quatro macros LPASS → `soundwire-qcom` (com `bind` manual via sysfs pros dois controladores) → `snd-soc-wcd-common`/`classh`/`mbhc` → `snd-soc-wcd938x`, o codec WCD938x apareceu no barramento (`/sys/bus/soundwire/devices/sdw:2:0:0217:010d:00:4` e `sdw:3:0:0217:010d:00:3` — vendor/part ID reais do WCD938x) e se vinculou ao driver. O `devices_deferred` esvaziou. **Nenhuma linha de código do kernel foi tocada** — só carregar os módulos que já estavam instalados, mas nunca eram puxados sozinhos no boot.

**Por que eles nunca eram autocarregados sozinhos:** os aliases de `modprobe` pra esses módulos existem certinho em `/lib/modules/.../modules.alias` (`depmod` não estava desatualizado) — então em teoria o `udev`/`systemd-udevd` deveria autocarregá-los via `MODALIAS` normalmente, como faz pra praticamente todo o resto do hardware da placa. Não investigamos a fundo *por que* esse autoload específico falha só com o Desktop ativo (GNOME provavelmente muda a ordem/timing de startup do `systemd-udevd` ou de algum outro serviço o suficiente pra essa cadeia de dependência de clock não fechar a tempo) — mas não precisamos entender o "porquê" do autoload falhar pra ter uma correção robusta: forçar o carregamento explicitamente resolve o efeito, independente da causa exata do autoload.

**Correção aplicada:** [scripts/lib/inner-fix-desktop-audio-soundwire.sh](../scripts/lib/inner-fix-desktop-audio-soundwire.sh) (chamado por [scripts/07d-fix-desktop-audio-soundwire.sh](../scripts/07d-fix-desktop-audio-soundwire.sh), só no fluxo Desktop do `build.sh`) grava `/etc/modules-load.d/dragon-q6a-audio.conf` listando os 13 módulos acima — `systemd-modules-load.service` carrega todos, bem cedo no boot, e o mecanismo de *deferred probe* do próprio kernel resolve a ordem de dependência sozinho (não precisa ser uma lista topologicamente ordenada; só precisa que todos eventualmente carreguem).

**Testado no hardware real após reboot limpo (sem nenhum hack de bind manual):** `aplay -l` mostra o card, som audível tanto pela **saída HDMI** quanto pelo **fone de ouvido** (P2), incluindo o teste padrão de canais "Front Left"/"Front Right" do `speaker-test`. Único reparo cosmético notado pelo usuário: uma leve distorção nesse teste de canais do fone — não investigada ainda, não impede o uso normal (música/vídeo/chamadas).

**Conclusão revisada:** o §6.1/§6.2 registram fielmente o processo de investigação da época (inclusive o teste do kernel `edge`, que continua sendo uma decisão válida e documentada — não foi tempo perdido, foi eliminação de hipótese), mas a conclusão final de "bug de corrida do upstream, sem solução no nosso escopo" estava **errada**. A causa raiz real era de configuração de boot (autoload de módulos), plenamente corrigível sem trocar de kernel nem patchear driver nenhum. Fica como lição registrada: quando um `deferred probe` nunca resolve sozinho, vale sempre checar `lsmod`/`/sys/kernel/debug/devices_deferred` antes de assumir que é um bug de driver — pode ser só um módulo que nunca chegou a carregar.

## 10. NPU (Hexagon DSP/HTP) funcionando de verdade — inferência real no hardware

Depois de fechar a v1.1.0 (áudio do Desktop corrigido), o objetivo seguinte foi tentar ativar a NPU (Hexagon Tensor Accelerator, até 12 TOPS) — algo que o §2/"Trade-off aceito" original tinha descartado como fora de escopo, achando que dependia de blobs proprietários sem suporte no kernel mainline. Essa suposição nunca tinha sido testada ao vivo — só investigada por cima. Testando de verdade, boa parte já funcionava.

### 10.1 Kernel: já pronto, sem precisar mexer em nada

Inspecionando o sistema ao vivo (mesma metodologia do §9): `remoteproc1` (cdsp) já reportava `running`, o módulo `fastrpc.ko` já estava carregado, e os nós `/dev/fastrpc-adsp`, `/dev/fastrpc-cdsp`, `/dev/fastrpc-cdsp-secure` já existiam — com os 12 contextos IOMMU (`compute-cb@N`) do device-tree corretamente vinculados. Ou seja: **toda a integração de kernel (remoteproc + FastRPC + proteção de memória via IOMMU) já vem pronta no mainline 6.18.2** que já estávamos usando. Isso normalmente é o ponto mais difícil em bring-up de placas Qualcomm — já estava resolvido.

### 10.2 Userspace: o que realmente faltava

Nada de biblioteca relacionada a rodar modelo (`libQnn*`, `libcdsprpc.so`, `libsnpe`) vinha instalado — esperado, já que isso é específico da stack de IA da Qualcomm, não faz parte de nenhum pacote apt padrão do Ubuntu. A peça central que faltava: **QAIRT SDK** (Qualcomm AI Runtime, antigo SNPE/QNN).

**Baixando o SDK:** a [documentação oficial da Radxa pra essa placa exata](https://docs.radxa.com/en/dragon/q6a/app-dev/npu-dev/qairt-install) indica a versão `2.42.0.251225`, disponível gratuitamente (edição "Community") em [softwarecenter.qualcomm.com](https://softwarecenter.qualcomm.com) — precisa de conta Qualcomm (gratuita), mas nenhum pagamento. O link direto de download (`softwarecenter.qualcomm.com/api/download/...`) dá 403 sem sessão autenticada — só funciona clicando "Download" logado no portal (confirmado testando com `curl` puro vs. navegador autenticado). O cadastro de conta nova teve um bug real do lado da Qualcomm (erro genérico "Sorry, we are not able to complete your registration" — reproduzido idêntico com "Brazil" e com "United States" como Work Location, confirmando que não era específico de país, e sim uma instabilidade passageira do backend deles); resolvido tentando de novo depois de alguns minutos.

Confirmado o hardware: `qcom,sc7280-cdsp-pas` (o binding do cDSP dessa placa reaproveita a família SC7280) e SoC `qcom,qcm6490` — no config do QAIRT isso mapeia pra **`dsp_arch: v68`, `soc_id: 35`**.

### 10.3 `libcdsprpc.so`: a peça que "faltava" não era proprietária

O SDK sozinho não é suficiente — ele espera `libcdsprpc.so` já presente no sistema (normalmente vem de uma BSP vendor). Rodando `qnn-platform-validator --backend dsp --testBackend` (ferramenta do próprio SDK, não precisa de nenhum modelo) confirmou isso exatamente:
```
Backend Hardware  : Supported
Backend Libraries : Not Found   # faltava libcdsprpc.so
```

A suposição inicial era que essa lib seria proprietária e inacessível — **errada**. `libadsprpc`/`libcdsprpc`/`libsdsprpc` são parte do projeto **[quic/fastrpc](https://github.com/quic/fastrpc)**, que a própria Qualcomm publicou como código aberto. A Radxa empacota esse projeto em `.deb` pronto: [`radxa-pkg/fastrpc`](https://github.com/radxa-pkg/fastrpc/releases) (pacotes `fastrpc`, `fastrpc-dev`, `libcdsprpc1`, `libadsprpc1`, `libsdsprpc1`, mais os "default listener" de cada DSP). Instalado, o pacote já resolve tudo sozinho:
- Cria o link `libcdsprpc.so -> libcdsprpc.so.1.0.0` (o nome sem versão que o QNN abre via `dlopen`).
- Traz uma regra udev própria (`60-fastrpc.rules`) que, quando o nó `/dev/fastrpc-cdsp` aparece, ativa automaticamente o daemon `cdsprpcd.service` via `ENV{SYSTEMD_WANTS}` — sem precisar de nenhum `systemctl enable` manual. Também cria o grupo `fastrpc` (mais correto que abrir os nós com `MODE=0666` pra qualquer usuário, como fizemos manualmente numa tentativa anterior, no §"regra udev" desta sessão — o script reproduzível usa o grupo, não a permissão aberta).
- O pacote traz um `setup-dsp.sh` (hook do `postinst`) que **já reconhece "Radxa Dragon Q6A" pelo nome** (`cat /sys/firmware/devicetree/base/model`) e cria `/usr/lib/dsp -> /usr/share/qcom/qcs6490/radxa/dragon-q6a/dsp` sozinho.

Reteste depois de instalar:
```
Backend Libraries : Found
Unit Test         : Failed   # ainda faltava o firmware do DSP em si
```

### 10.4 Firmware do DSP: mais dois pacotes da Radxa

O `qnn-platform-validator` ainda falhava tentando carregar um "skel" de teste (`libQnnHtpV68CalculatorStub.so`) — faltava o **firmware que roda de fato dentro do cDSP** (o `fastrpc_shell_3`, o "carregador" que permite o DSP aceitar bibliotecas não assinadas em modo desenvolvimento, mais as libs de NN/visão que ficam ao lado dele). Dois pacotes resolveram:
- [`radxa-pkg/radxa-firmware`](https://github.com/radxa-pkg/radxa-firmware/releases) → `radxa-firmware-qcs6490_*.deb` (traz `/usr/share/qcom/qcs6490/radxa/dragon-q6a/dsp/{adsp,cdsp}/*`, incluindo `fastrpc_shell_3`/`fastrpc_shell_unsigned_3`).
- [`radxa-pkg/audioreach-topology`](https://github.com/radxa-pkg/audioreach-topology/releases) → `firmware-qcom-audioreach_*.deb` (dependência do pacote acima).

Com os dois instalados e `ADSP_LIBRARY_PATH` apontando pro diretório de teste + `/usr/lib/dsp/cdsp`, o teste passou de verdade:
```
Unit Test on the backend DSP: Passed.
QNN is supported for backend DSP on the device.
```

### 10.5 Prova de fogo: LLM rodando de verdade na NPU

Em vez de converter um modelo do zero (exigiria um host x86_64 com o SDK completo, ver §10.6), usamos um modelo **já pré-quantizado pra essa combinação exata de placa**: [`radxa/Llama3.2-1B-4096-qairt-v68`](https://modelscope.cn/models/radxa/Llama3.2-1B-4096-qairt-v68) no ModelScope — Llama 3.2 1B, contexto 4096, já compilado pro Hexagon v68 (~1,78GB de peso quantizado + tokenizer + o runtime `genie-t2t-run`/`libGenie.so` da própria Qualcomm, o executor de LLM do QAIRT).

Baixado (via `curl` direto na API do ModelScope, sem precisar de conta) e rodado:
```bash
export LD_LIBRARY_PATH="$PWD:$LD_LIBRARY_PATH"
export ADSP_LIBRARY_PATH="$PWD;/usr/lib/dsp/cdsp"
./genie-t2t-run -c htp-model-config-llama32-1b-gqa.json -p "What is the capital of France? Answer in one short sentence."
```
Resultado, ao vivo, na Q6A:
```
[PROMPT]: What is the capital of France? Answer in one short sentence.
[BEGIN]:  Paris is the capital of France.[END]
```
~7,8s no total (a maior parte é carregar o modelo de 1,78GB pela primeira vez). Resposta correta, coerente, **gerada de verdade no Hexagon DSP** — não é fallback de CPU (o `htp_backend_ext_config.json` do modelo especifica `soc_id: 35, dsp_arch: v68`, batendo exatamente com o hardware, e o backend QNN usado é `QnnHtp`).

### 10.6 O que entra na imagem (e o que fica de fora, de propósito)

Consolidado em [scripts/02i-install-npu-runtime.sh](../scripts/02i-install-npu-runtime.sh) + [scripts/lib/inner-install-npu-runtime.sh](../scripts/lib/inner-install-npu-runtime.sh), plugado no `build.sh` pra **Server e Desktop** (a NPU não é específica de nenhum dos dois): instala `fastrpc`/`fastrpc-dev`/`libcdsprpc1`/`libadsprpc1`/`libsdsprpc1` + os "default listener" de cada DSP, mais `firmware-qcom-audioreach` e `radxa-firmware-qcs6490` — sempre pegando a release mais recente de cada repositório `radxa-pkg` (mesmo padrão do driver Wi-Fi `aic8800` em §4.3). Usuário padrão (`radxa`) adicionado ao grupo `fastrpc` (a regra udev do próprio pacote cuida do resto).

**Não entra na imagem, de propósito:** o QAIRT SDK em si (~2GB, ferramentas de desenvolvimento — conversão/quantização de modelo, `qnn-net-run`, etc.). É ferramenta de desenvolvedor, baixada à parte quando necessário, do mesmo jeito que não faz sentido embutir o Android NDK inteiro numa imagem de celular. O que a imagem já deixa pronto é a *fundação*: kernel, FastRPC, firmware do DSP, permissões — assim que alguém baixa o SDK (ou um runtime pronto como o Genie), já funciona de primeira, sem precisar caçar mais nenhuma peça.

**Ainda não testado:** rodar a conversão de modelo do zero (ONNX/PyTorch → DLC → quantizado → context binary), que exige um host x86_64 Ubuntu 22.04 (conforme a doc da Radxa) — não testado ainda porque o teste com o Llama 3.2 pré-quantizado já provou que a NPU funciona de ponta a ponta; a conversão fica como próximo passo se surgir necessidade de rodar um modelo customizado.

### 10.7 Gap real encontrado em uso: grupo `fastrpc` só cobria o usuário `radxa` de fábrica

Testando em hardware real após a v1.2.0 (imagem já flashada e em uso, `apt upgrade` incluso — ver §5.1), `id` mostrou que o usuário não estava no grupo `fastrpc`, apesar do runtime completo estar instalado e o `remoteproc` (`adsp`/`cdsp`) rodando. Causa: [scripts/lib/inner-install-npu-runtime.sh](../scripts/lib/inner-install-npu-runtime.sh) faz `usermod -aG fastrpc radxa` — só ajuda quem mantém o usuário padrão. Quem cria a própria conta no primeiro login e apaga o `radxa` (fluxo comum de quem usa esta imagem) fica sem acesso a `/dev/fastrpc-*` até rodar `usermod` manualmente.

Corrigido de vez, sem depender de nenhum usuário específico: uma regra udev própria ([scripts/lib/61-fastrpc-uaccess.rules](../scripts/lib/61-fastrpc-uaccess.rules), instalada junto pelo mesmo script) adiciona a tag `uaccess` aos nós `fastrpc-*` — o mesmo mecanismo do `systemd-logind` que já libera webcam, placa de som e pendrive USB pra quem está logado no console/seat ativo, dinamicamente, sem grupo fixo. `OWNER`/`GROUP`/`MODE` do pacote original continuam intactos (`root:fastrpc`, `0640`); só ganha acesso extra quem está com sessão ativa na tela.

Confirmado ao vivo, aplicando a regra manualmente (`udevadm control --reload` + `udevadm trigger`) num sistema já em uso, sem o usuário no grupo `fastrpc`:
```
$ getfacl /dev/fastrpc-cdsp
# file: dev/fastrpc-cdsp
# owner: root
# group: fastrpc
user::rw-
user:rafaelwms:rw-
group::r--
mask::rw-
other::---
```
A linha `user:rafaelwms:rw-` é a ACL dinâmica — sessão ativa, sem estar no grupo. Vira release **v1.2.1**.

## 11. Kernel 7.2.9 (Armbian `edge`): HDMI volta a funcionar — v1.3.0

Os §4.11 e §6.1-bis documentam que o 7.0 e o 7.2.3 quebravam o HDMI nessa placa. Reteste com o **7.2.9** (Armbian `edge`, tag `v7.2.9`, mais os patches de DisplayPort/DPU que o Armbian mantém pro QCS6490): **o HDMI funciona**. O patch Armbian 0010 já está presente no 7.2.9 e é descartado no build (`KERNEL_DROP_PATCHES` em `scripts/00-build-kernel.sh`).

Bug de build corrigido junto: o purge de `linux-headers` na limpeza usava uma lista com dois nomes; o apt abortava o purge inteiro e o aic8800 sumia do `modules.dep`. Agora usa o glob `'linux-headers-*-qcs6490'`.

**Confirmado em hardware (Desktop, 7.2.9-edge-qcs6490):** HDMI, Wi-Fi, Bluetooth, áudio (fone + HDMI), NPU (`/dev/fastrpc-adsp` e `-cdsp`, adsp/cdsp `running`), `apt update && apt upgrade -y` sem quebra, boot pelo slot NVMe nativo (PCIe Gen3 x2), cedilha via `~/.XCompose`.

**Observações (não bloqueiam):**
- dmesg: erros do DSP em `DISPLAY_PORT_RX_0` (`-22`) e `din/dout-ports mismatch` do SoundWire; não afetam o áudio testado.
- `systemd-modules-load.service` falhou uma vez no boot; ao rodar de novo, carregou sem erro. Causa não identificada.
- Fone: uma vez, só o canal direito tocou. `Headphone Jack` estava `off` e `MBHC Switch` também; após reconectar o plug o jack foi detectado (`on`) e os dois canais voltaram. Nada foi alterado no mixer. Não reproduzido ainda; causa raiz não confirmada.
- Imagem Server: gravada num SSD SATA em case USB e testada em hardware pelo dono, com sucesso.

- Server testado em hardware (boot de SATA em case USB; Wi-Fi, Bluetooth, NPU, `apt upgrade` + reboot, `systemctl --failed` vazio). Banner `trace_printk() ... DEBUG kernel` no dmesg vem do carregamento do aic8800; só mensagem.
- Impressão do dono: o 7.2.9 parece mais estável e rápido que o 6.18.2.
- "Atualizador de programas" (GUI) em loop oferecendo a mesma atualização, já conhecido na versão anterior. Na máquina de teste, o `apt-get upgrade` quer *reverter* o `firefox` do pacote de transição Ubuntu (`1:1snap1-0ubuntu8`, que usa snap) para o `.deb` nativo do repo da Mozilla (pin 1000, versão 157.x sem epoch), o que provavelmente alimenta o loop. Origem ainda não confirmada.

- App *Recursos* (GNOME): mostra "Cortex-A55" (lê só o cpu0; o QCS6490 é 4x A55 + 4x A78), GPU quase toda `N/D` (Adreno é dispositivo de plataforma, sem PCI; há `devfreq` em `3d00000.gpu` que o app não lê) e não tem NPU (a Hexagon usa FastRPC, sem `/dev/accel`). Configurações > Sobre mostra "Cortex-A78 x 4 Cortex-A55 x 4" e "FD643" corretamente. Cosmético; opção futura: comando `q6a-info`.

**Decisão:** 7.2.9 como kernel padrão; 6.18.2 continua disponível com `KERNEL_BRANCH=current scripts/build.sh`.

## Fontes consultadas

- [docs.radxa.com/en/dragon/q6a](https://docs.radxa.com/en/dragon/q6a) — specs, getting started, instalação em NVMe, FAQ
- [radxa.com/products/dragon/q6a](https://radxa.com/products/dragon/q6a/) — imagens oficiais/terceiros
- [github.com/armbian/build](https://github.com/armbian/build) — `config/boards/radxa-dragon-q6a.conf`, `config/sources/families/qcs6490.conf`, patches
- [github.com/armbian/build/pull/10019](https://github.com/armbian/build/pull/10019) — fix do UCM de áudio
- [github.com/armbian/firmware/pull/129](https://github.com/armbian/firmware/pull/129) — fix dos blobs adsp/cdsp
- [github.com/linux-msm/audioreach-topology](https://github.com/linux-msm/audioreach-topology/blob/main/QCS6490-Radxa-Dragon-Q6A.m4) — topologia de áudio
- [docs.armbian.com/build-framework/commands/basic](https://docs.armbian.com/build-framework/commands/basic/) — comandos `kernel`/`uboot`/`build`
- [gist.github.com/Foadsf](https://gist.github.com/Foadsf/3cc2e0ed357c3ac7180589701bf83284) — relato de experiência (NPU/FastRPC é o ponto mais espinhoso)
