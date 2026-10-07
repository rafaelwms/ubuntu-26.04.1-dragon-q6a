# Ubuntu 26.04.1 "Resolute Raccoon" for the Radxa Dragon Q6A

![Real Dragon Q6A running the Desktop image — fastfetch output](docs/images/fastfetch.png)

Custom Ubuntu 26.04.1 LTS build for the [Radxa Dragon Q6A](https://radxa.com/products/dragon/q6a/) (Qualcomm QCS6490) — **Server** and **Desktop (GNOME)** images, both fixing the HDMI-breaks-after-update and audio bugs of the stock Radxa image.

Sibling project of [kali-radxa-dragon-q6a](https://github.com/rafaelwms/kali-radxa-dragon-q6a).

🇧🇷 **[Leia em português mais abaixo](#português)**

---

## English

### What you get

| | Server | Desktop |
|---|---|---|
| Base | Ubuntu 26.04.1 LTS arm64, kernel 7.2.9 (mainline, via Armbian `edge`; 6.18.2 available with `KERNEL_BRANCH=current`) | Same base + `ubuntu-desktop-minimal` (GNOME, no office suite/games) |
| HDMI | ✅ hardware-accelerated (Adreno GPU) | ✅ same |
| Wi-Fi + Bluetooth | ✅ onboard, native driver | ✅ same |
| Audio | ✅ works (headphone + HDMI) | ✅ same (needed an extra fix, see below) |
| NPU (Hexagon DSP, AI) | ✅ runtime ready out of the box | ✅ same |
| `apt upgrade` | ✅ confirmed does **not** break HDMI | ✅ same |
| Browser | — | Firefox (native `.deb`, official Mozilla repo — no snap) |
| Software center | — | `gnome-software` (native, no snap) |
| Default login | `radxa` / `radxa` — change it on first boot (`passwd`) | same |

Root partition grows automatically to fill the whole disk on first boot. Each device gets its own unique `machine-id`, generated on first boot.

![Desktop image, GNOME, on real Dragon Q6A hardware](docs/images/desktop.png)

![Clean GNOME desktop on the Dragon Q6A](docs/images/desktop-clean.webp)

![GNOME Settings > About: Radxa Dragon Q6A, 4x Cortex-A78 + 4x Cortex-A55, kernel 7.2.9](docs/images/settings-about.webp)

![System Details: Adreno FD643 graphics, Wayland, GNOME 50, Linux 7.2.9-edge-qcs6490](docs/images/system-details.webp)

> Cosmetic note: the GNOME *Resources* app shows only "Cortex-A55" for the CPU, `N/D` for most GPU fields and has no NPU page. That comes from how the app (and upstream Linux) expose Qualcomm hardware, not from the image. GNOME Settings > About reports the CPU and GPU correctly.

### NPU (AI acceleration)

Both images ship with the Hexagon DSP/NPU runtime pre-installed and working — FastRPC transport (open source, `github.com/quic/fastrpc`), the DSP-side firmware, and permissions all set up out of the box. Confirmed live on real hardware: a Llama 3.2 1B model running actual inference on the NPU (not the CPU), via Qualcomm's Genie runtime.

Access to `/dev/fastrpc-*` is granted dynamically (via `systemd-logind`'s `uaccess`, the same mechanism that hands you the webcam or sound card) to whoever is logged into the console — so it works out of the box for **any** user, including one you create yourself after wiping the default `radxa` account, no manual `usermod` needed.

What's *not* bundled, by design: Qualcomm's QAIRT SDK itself (~2GB of model-conversion tooling, free but requires a Qualcomm account to download) — that's a developer tool, not part of the OS, same reason we don't ship the Android NDK on a phone. Grab it from [Qualcomm Software Center](https://softwarecenter.qualcomm.com) when you want to convert/run your own models; the runtime foundation on the device is already there waiting for it. Full walkthrough in [docs/pesquisa.md, section 10](docs/pesquisa.md).

### Install a pre-built image

1. Go to [Releases](../../releases) and download every `.part*` file for the image you want (Server **or** Desktop — don't mix them), plus the two `SHA256SUMS-*.txt` files.
2. Run the interactive installer for your OS — it verifies checksums, reassembles the image, and flashes it, asking you to confirm the exact target device before writing anything:

   ```bash
   ./install.sh       # Linux
   ./install_mac.sh   # macOS
   ```

   (Both available in English and Portuguese — they ask which one at startup. The macOS version uses `diskutil`/raw-disk writes instead of `lsblk`/`dd` directly, since that's how flashing works there.)

Or do it by hand:

```bash
sha256sum -c SHA256SUMS-parts.txt --ignore-missing
cat radxa-dragon-q6a_resolute_<server|desktop>_final.img.xz.part* > image.img.xz
sha256sum -c SHA256SUMS-full.txt --ignore-missing
xzcat image.img.xz | sudo dd of=/dev/YOUR_DEVICE bs=4M status=progress conv=fsync
```

### Build it yourself from source

No need to download anything from Releases — this reproduces the whole pipeline (kernel build, rootfs, firmware, all the fixes below) from scratch:

```bash
./scripts/build.sh
```

Needs Docker and about 15GB of free disk space. Takes a while (kernel build is fast thanks to Armbian's remote cache; `debootstrap` + package installs are the bulk of the time). Also bilingual, interactive.

### The journey (short version)

The stock Radxa OS image for this board has two known problems: **HDMI stops working after `apt upgrade`**, and **audio never worked at all** (Radxa's own docs warn against plain `apt upgrade` for the first one; the second was reported against our sibling Kali project too). Instead of patching the stock image, we built Ubuntu from scratch on top of a validated, mainline-adjacent foundation:

- **Bootloader, corrected by inspecting the real hardware.** Generic Armbian docs suggested GRUB; mounting the actual Kali installation's ESP showed it's plain **systemd-boot** (Boot Loader Specification), with the device tree delivered by the UEFI firmware itself — no bootloader-side DTB management needed. This shaped the whole image layout.
- **Audio root-caused for real, not guessed.** Live inspection of the working Kali install found a broken symlink in `alsa-ucm-conf` pointing at a directory that doesn't exist in the stock package version — confirmed against two upstream Armbian fixes for this exact board. A Radxa backport of `alsa-ucm-conf` plus the correct UCM activation sequence (`alsaucm ... set _verb HiFi set _enadev Headphones`) got real, audible sound working on the Server image.
- **Wrong assumption caught and corrected mid-project.** Wi-Fi was initially assumed to need an external USB dongle (missing device-tree node for the PCIe path). Testing without one showed it worked anyway — the onboard module uses the same AIC8800-family chip over an internal USB path, confirmed by matching the exact device-tree node. No dongle needed after all.
- **`apt upgrade` resilience validated on real hardware** — the exact problem that motivated this whole project, tested directly: full package upgrade, reboot, HDMI and everything else still working. (A harmless cosmetic side effect — a duplicate boot-menu entry from systemd's own `kernel-install` — was root-caused and fixed with a small self-healing service.)
- **Newer kernel: rejected first, adopted later.** Kernel 7.2.3 broke HDMI on this board (a regression the Radxa team confirmed), so v1.2.x stayed on 6.18.2. Kernel 7.2.9 plus the DisplayPort/DPU patches Armbian carries for the QCS6490 fixed it; v1.3.0 ships 7.2.9, confirmed on hardware (HDMI, Wi-Fi, Bluetooth, audio, NPU, `apt upgrade`, native NVMe boot).
- **Desktop audio: root cause found for real, fixed.** What looked like an unfixable upstream kernel race turned out to be simpler: on the Desktop image, the SoundWire controller, the LPASS codec-macro clocks, and the WCD938x codec driver never get autoloaded at boot, so the ALSA card never registers (confirmed live: manually `modprobe`-ing them in the right order made the card appear immediately, no kernel patch needed). Fixed by explicitly loading those modules via `systemd-modules-load.service` (see [scripts/07d-fix-desktop-audio-soundwire.sh](scripts/07d-fix-desktop-audio-soundwire.sh)) — confirmed working on real hardware, both headphone and HDMI output, after a clean reboot. Details in [docs/pesquisa.md, section 6.1](docs/pesquisa.md).
- **A quieter bug found by accident:** every device flashed from the same image was getting the *exact same* `machine-id` (baked in by `systemd` during the build's `apt install`, never reset) — fixed by clearing it as the last build step, so each device generates its own on first boot.

The full, warts-and-included technical log — every dead end, every root cause, every command — is in [`docs/pesquisa.md`](docs/pesquisa.md) (in Portuguese). The commit history tells the same story chronologically if you'd rather read it that way.

### Repository structure

```
install.sh          interactive installer, Linux (flash a pre-built release)
install_mac.sh       interactive installer, macOS
scripts/build.sh     interactive orchestrator (build from source)
scripts/             the actual build pipeline, one numbered script per step
scripts/experiments/ things we tried and rejected (kept for the record)
docs/pesquisa.md     the full technical research log (Portuguese)
```

### Credits

🤖 Part of this project was built pair-programming with [Claude Code](https://claude.com/claude-code).

### License

[MIT](LICENSE).

---

## Português

### O que você tem aqui

| | Server | Desktop |
|---|---|---|
| Base | Ubuntu 26.04.1 LTS arm64, kernel 7.2.9 (mainline, via Armbian `edge`; 6.18.2 available with `KERNEL_BRANCH=current`) | Mesma base + `ubuntu-desktop-minimal` (GNOME, sem suíte de escritório/jogos) |
| HDMI | ✅ com aceleração de GPU (Adreno) | ✅ igual |
| Wi-Fi + Bluetooth | ✅ onboard, driver nativo | ✅ igual |
| Áudio | ✅ funciona (fone + HDMI) | ✅ igual (precisou de um fix extra, ver abaixo) |
| NPU (Hexagon DSP, IA) | ✅ runtime pronto de fábrica | ✅ igual |
| `apt upgrade` | ✅ confirmado que não quebra o HDMI | ✅ igual |
| Navegador | — | Firefox (`.deb` nativo, repo oficial da Mozilla — sem snap) |
| Central de software | — | `gnome-software` (nativo, sem snap) |
| Login padrão | `radxa` / `radxa` — troque no primeiro boot (`passwd`) | igual |

A partição raiz cresce sozinha pra ocupar o disco todo no primeiro boot. Cada aparelho gera seu próprio `machine-id` único no primeiro boot.

![Imagem Desktop, GNOME, rodando no hardware real da Dragon Q6A](docs/images/desktop.png)

![Desktop GNOME limpo na Dragon Q6A](docs/images/desktop-clean.webp)

![Configurações do GNOME > Sobre: Radxa Dragon Q6A, 4x Cortex-A78 + 4x Cortex-A55, kernel 7.2.9](docs/images/settings-about.webp)

![Detalhes do sistema: gráficos Adreno FD643, Wayland, GNOME 50, Linux 7.2.9-edge-qcs6490](docs/images/system-details.webp)

> Nota estética: o app *Recursos* do GNOME mostra só "Cortex-A55" na CPU, `N/D` na maior parte da GPU e não tem página de NPU. Isso vem de como o app (e o Linux upstream) expõem o hardware Qualcomm, não da imagem. Em Configurações > Sobre, CPU e GPU aparecem corretas.

### NPU (aceleração de IA)

As duas imagens já saem com o runtime da NPU/Hexagon DSP instalado e funcionando — transporte FastRPC (open source, `github.com/quic/fastrpc`), firmware do lado do DSP, e permissões, tudo pronto de fábrica. Confirmado ao vivo no hardware real: um modelo Llama 3.2 1B rodando inferência de verdade na NPU (não na CPU), via runtime Genie da Qualcomm.

O acesso a `/dev/fastrpc-*` é concedido dinamicamente (via `uaccess` do `systemd-logind`, o mesmo mecanismo que libera webcam ou placa de som) pra quem estiver logado no console — funciona de fábrica pra **qualquer** usuário, inclusive um que você mesmo crie depois de apagar a conta padrão `radxa`, sem precisar rodar `usermod` na mão.

O que **não** vem embutido, de propósito: o QAIRT SDK da Qualcomm em si (~2GB de ferramentas de conversão de modelo, grátis mas exige conta Qualcomm pra baixar) — é ferramenta de desenvolvedor, não faz parte do SO, pelo mesmo motivo que não embutimos o Android NDK num celular. Baixe em [Qualcomm Software Center](https://softwarecenter.qualcomm.com) quando quiser converter/rodar seus próprios modelos — a base no aparelho já está pronta esperando por ele. Passo a passo completo em [docs/pesquisa.md, seção 10](docs/pesquisa.md).

### Instalar uma imagem pronta

1. Vá em [Releases](../../releases) e baixe todas as partes (`.part*`) da imagem que você quer (Server **ou** Desktop — não misture), mais os dois arquivos `SHA256SUMS-*.txt`.
2. Rode o instalador interativo do seu sistema — ele confere os checksums, reconstrói a imagem, e grava, pedindo pra você confirmar o dispositivo de destino antes de escrever qualquer coisa:

   ```bash
   ./install.sh       # Linux
   ./install_mac.sh   # macOS
   ```

   (Os dois em português e inglês — perguntam qual no início. A versão de macOS usa `diskutil`/gravação no disco raw em vez de `lsblk`/`dd` direto, que é como funciona por lá.)

Ou na mão:

```bash
sha256sum -c SHA256SUMS-parts.txt --ignore-missing
cat radxa-dragon-q6a_resolute_<server|desktop>_final.img.xz.part* > imagem.img.xz
sha256sum -c SHA256SUMS-full.txt --ignore-missing
xzcat imagem.img.xz | sudo dd of=/dev/SEU_DISPOSITIVO bs=4M status=progress conv=fsync
```

### Construir você mesmo, a partir do código-fonte

Sem precisar baixar nada das Releases — isso reproduz o pipeline inteiro (build do kernel, rootfs, firmware, todos os fixes abaixo) do zero:

```bash
./scripts/build.sh
```

Precisa de Docker e uns 15GB de espaço livre. Demora um tempo (o build do kernel é rápido graças ao cache remoto do Armbian; o `debootstrap` + instalação de pacotes é que consome a maior parte do tempo). Também bilíngue, interativo.

### A jornada (versão resumida)

A imagem stock da Radxa OS pra essa placa tem dois problemas conhecidos: **o HDMI para de funcionar depois de um `apt upgrade`**, e **o áudio nunca funcionou** (a própria documentação da Radxa avisa contra `apt upgrade` puro por causa do primeiro; o segundo já tinha sido relatado no nosso projeto irmão, o Kali). Em vez de remendar a imagem stock, construímos o Ubuntu do zero em cima de uma base validada, próxima do mainline:

- **Bootloader, corrigido inspecionando o hardware de verdade.** A documentação genérica do Armbian sugeria GRUB; montar a ESP da instalação Kali real mostrou que é **systemd-boot** puro (Boot Loader Specification), com o device tree entregue pelo próprio firmware UEFI — sem precisar gerenciar DTB no bootloader. Isso moldou toda a arquitetura da imagem.
- **Áudio com causa raiz confirmada de verdade, não só suposição.** Inspecionar ao vivo a instalação Kali funcionando achou um symlink quebrado no `alsa-ucm-conf`, apontando pra um diretório que não existe na versão stock do pacote — confirmado contra dois fixes do Armbian pra essa placa exata. Um backport da Radxa do `alsa-ucm-conf`, mais a sequência certa de ativação do UCM (`alsaucm ... set _verb HiFi set _enadev Headphones`), fez o som sair de verdade, audível, no Server.
- **Suposição errada, pega e corrigida no meio do projeto.** Achávamos que o Wi-Fi precisava de um dongle USB externo (faltava o nó de device-tree do caminho PCIe). Testando sem dongle nenhum, funcionou do mesmo jeito — o módulo onboard usa o mesmo chip da família AIC8800, só que por um caminho USB interno, confirmado batendo o nó exato do device-tree. No fim, dongle nenhum era necessário.
- **Resiliência do `apt upgrade` validada no hardware real** — exatamente o problema que motivou o projeto inteiro, testado direto: upgrade completo de pacotes, reinício, HDMI e tudo mais continuando normal. (Um efeito colateral cosmético e inofensivo — uma entrada duplicada no menu de boot, criada pelo próprio `kernel-install` do systemd — teve a causa raiz encontrada e corrigida com um pequeno serviço que se autocorrige.)
- **Kernel novo: rejeitado primeiro, adotado depois.** O kernel 7.2.3 quebrava o HDMI nessa placa (regressão confirmada pela Radxa), então a v1.2.x ficou no 6.18.2. O kernel 7.2.9 mais os patches de DisplayPort/DPU que o Armbian mantém pro QCS6490 resolveram; a v1.3.0 entrega o 7.2.9, confirmado no hardware (HDMI, Wi-Fi, Bluetooth, áudio, NPU, `apt upgrade`, boot NVMe nativo).
- **Áudio do Desktop: causa raiz encontrada de verdade, corrigida.** O que parecia ser uma corrida (race condition) irrecuperável do kernel mainline era, na real, mais simples: na imagem Desktop, o controlador SoundWire, os clocks das "macros" de codec do LPASS e o driver do codec WCD938x nunca são carregados sozinhos no boot, então o card ALSA nunca termina de se registrar (confirmado ao vivo: dar `modprobe` manual neles na ordem certa fez o card aparecer na hora, sem precisar de nenhum patch de kernel). Corrigido carregando esses módulos explicitamente via `systemd-modules-load.service` (ver [scripts/07d-fix-desktop-audio-soundwire.sh](scripts/07d-fix-desktop-audio-soundwire.sh)) — confirmado funcionando no hardware real, fone e HDMI, depois de um reboot limpo. Detalhes em [docs/pesquisa.md, seção 6.1](docs/pesquisa.md).
- **Um bug mais discreto, achado por acaso:** todo aparelho gravado com a mesma imagem estava saindo com o **mesmo `machine-id`** (gerado pelo `systemd` durante o `apt install` do build, nunca zerado depois) — corrigido zerando ele como último passo do build, cada aparelho gera o seu no primeiro boot.

O log técnico completo, sem cortes — cada beco sem saída, cada causa raiz, cada comando — está em [`docs/pesquisa.md`](docs/pesquisa.md). O histórico de commits conta a mesma história em ordem cronológica, se preferir ler assim.

### Estrutura do repositório

```
install.sh          instalador interativo, Linux (grava uma release pronta)
install_mac.sh       instalador interativo, macOS
scripts/build.sh     orquestrador interativo (constrói a partir do código-fonte)
scripts/             o pipeline de build de verdade, um script numerado por etapa
scripts/experiments/ coisas que tentamos e descartamos (mantidas pro registro)
docs/pesquisa.md     o log técnico completo de pesquisa
```

### Créditos

🤖 Parte deste projeto foi construída em par com [Claude Code](https://claude.com/claude-code).

### Licença

[MIT](LICENSE).
