## Ubuntu 26.04.1 LTS "Resolute Raccoon" for the Radxa Dragon Q6A — v1.3.0 (Linux 7.2.9)

Custom Ubuntu 26.04.1 LTS images for the [Radxa Dragon Q6A](https://radxa.com/products/dragon/q6a/) (Qualcomm QCS6490), fixing the problems the stock Radxa OS image has on this board: **HDMI breaking after `apt upgrade`**, and **audio never working at all**.

Full story, technical root causes, and every dead end we hit along the way: see the [README](../../blob/main/README.md) and [docs/pesquisa.md](../../blob/main/docs/pesquisa.md).

### What's new in v1.3.0

**Kernel bump: Linux 6.18.2 → 7.2.9** (mainline stable, via the Armbian `edge` branch for this board, pinned to tag `v7.2.9`). The 7.2.3 kernel we tested earlier broke HDMI on this board; with 7.2.9 plus the DisplayPort/DPU patches Armbian carries for the QCS6490, **HDMI works** — confirmed on real hardware together with Wi-Fi, Bluetooth and audio (Desktop image booted from NVMe over USB 3.0).

Also fixed in the build: the cleanup step could silently fail to purge build tools, leaving the out-of-tree Wi-Fi/BT driver (aic8800) out of `modules.dep`. The driver is rebuilt against 7.2.9 and registered correctly.

Both **Server** and **Desktop** images were rebuilt. Prefer the previous kernel? It remains available: build with `KERNEL_BRANCH=current scripts/build.sh` (6.18.2, the one Radxa officially recommends), or use the v1.2.1 images.

### What's in this release

| | Server | Desktop |
|---|---|---|
| Kernel | 7.2.9 (mainline, via Armbian edge) | same |
| HDMI | ✅ confirmed on 7.2.9 (Desktop) | ✅ same |
| Wi-Fi + Bluetooth | ✅ onboard, native (confirmed on Desktop and Server) | ✅ same |
| Audio | ✅ headphone + HDMI (confirmed on Desktop and Server) | ✅ same |
| NPU (Hexagon DSP, AI) | ✅ `/dev/fastrpc-*` + adsp/cdsp running on 7.2.9 (Desktop) | ✅ same |
| `apt upgrade` | ✅ confirmed on 7.2.9 (Desktop): does not break HDMI | ✅ same |
| Extras | — | GNOME (`ubuntu-desktop-minimal`), Firefox (native, no snap), `gnome-software` |

Default login: `radxa` / `radxa` — **change the password on first boot** (`passwd`). Root partition and machine identity are generated fresh on each device's first boot.

### Known limitations

- The GUI "Software Updater" may offer the same update again and again (a loop). Known since the previous release, harmless: `sudo apt update && sudo apt upgrade` works normally.
- Desktop: the same image/SSD boots both from an external NVMe case over USB 3.0 and from the native NVMe slot.
- Headphone jack: once, after boot, only the right channel played until the plug was reseated (jack detection reported `off`). Replugging fixed it; not yet reproduced, root cause unconfirmed.
- Converting/running a *custom* AI model still requires downloading the QAIRT SDK separately (free, Qualcomm account required) — that's expected, not a bug.

### How to install

Each image is split into parts (~1.5GB each) to fit GitHub's release asset limits — download **all parts of the image you want** (don't mix Server and Desktop parts), plus both `SHA256SUMS-*.txt` files, then either:

**Use the interactive installer for your OS** (recommended — verifies checksums, reassembles, and flashes for you, asking you to confirm the target device first):
```bash
git clone https://github.com/rafaelwms/ubuntu-26.04.1-dragon-q6a.git
cd ubuntu-26.04.1-dragon-q6a
./install.sh       # Linux
./install_mac.sh   # macOS
```

**Or do it by hand (Linux):**
```bash
sha256sum -c SHA256SUMS-parts.txt --ignore-missing
cat radxa-dragon-q6a_resolute_<server|desktop>.img.xz.part* > image.img.xz
sha256sum -c SHA256SUMS-full.txt --ignore-missing
xzcat image.img.xz | sudo dd of=/dev/YOUR_DEVICE bs=4M status=progress conv=fsync
```

⚠️ Triple-check the target device with `lsblk` first — this erases it completely.

---

## Ubuntu 26.04.1 LTS "Resolute Raccoon" para a Radxa Dragon Q6A — v1.3.0 (Linux 7.2.9)

Imagens customizadas de Ubuntu 26.04.1 LTS pra [Radxa Dragon Q6A](https://radxa.com/products/dragon/q6a/) (Qualcomm QCS6490), corrigindo os problemas que a imagem stock da Radxa tem nessa placa: **o HDMI para de funcionar depois de um `apt upgrade`**, e **o áudio nunca funciona**.

História completa, causas raiz técnicas e cada beco sem saída pelo caminho: ver o [README](../../blob/main/README.md) e [docs/pesquisa.md](../../blob/main/docs/pesquisa.md).

### O que mudou na v1.3.0

**Troca de kernel: Linux 6.18.2 → 7.2.9** (mainline estável, via branch `edge` do Armbian pra essa placa, fixado na tag `v7.2.9`). O kernel 7.2.3 que testamos antes quebrava o HDMI nessa placa; com o 7.2.9 mais os patches de DisplayPort/DPU que o Armbian mantém pro QCS6490, **o HDMI funciona** — confirmado no hardware real junto com Wi-Fi, Bluetooth e áudio (imagem Desktop bootada de um NVMe via USB 3.0).

Também corrigido no build: a etapa de limpeza podia falhar em silêncio ao remover as ferramentas de compilação, deixando o driver Wi-Fi/BT fora-da-árvore (aic8800) fora do `modules.dep`. O driver é recompilado contra o 7.2.9 e registrado direitinho.

As imagens **Server** e **Desktop** foram reconstruídas. Prefere o kernel anterior? Continua disponível: compile com `KERNEL_BRANCH=current scripts/build.sh` (6.18.2, o que a Radxa recomenda oficialmente), ou use as imagens da v1.2.1.

### O que tem nesta release

| | Server | Desktop |
|---|---|---|
| Kernel | 7.2.9 (mainline, via Armbian edge) | igual |
| HDMI | ✅ confirmado no 7.2.9 (Desktop) | ✅ igual |
| Wi-Fi + Bluetooth | ✅ onboard, nativo (confirmado no Desktop) | ✅ igual |
| Áudio | ✅ fone + HDMI (confirmado no Desktop) | ✅ igual |
| NPU (Hexagon DSP, IA) | ✅ `/dev/fastrpc-*` + adsp/cdsp rodando no 7.2.9 (Desktop) | ✅ igual |
| `apt upgrade` | ✅ confirmado no 7.2.9 (Desktop): não quebra o HDMI | ✅ igual |
| Extras | — | GNOME (`ubuntu-desktop-minimal`), Firefox (nativo, sem snap), `gnome-software` |

Login padrão: `radxa` / `radxa` — **troque a senha no primeiro boot** (`passwd`). A partição raiz e a identidade da máquina são geradas do zero no primeiro boot de cada aparelho.

### Limitações conhecidas

- O "Atualizador de programas" da interface gráfica pode oferecer a mesma atualização repetidamente (loop). Conhecido desde a versão anterior, inofensivo: `sudo apt update && sudo apt upgrade` funciona normalmente.
- Desktop: a mesma imagem/SSD dá boot tanto num case NVMe externo via USB 3.0 quanto no slot NVMe nativo.
- Fone de ouvido: uma vez, após o boot, só o canal direito tocou até reconectar o plug (a detecção do jack estava `off`). Reconectar resolveu; ainda não reproduzido, causa raiz não confirmada.
- Converter/rodar um modelo de IA *customizado* ainda exige baixar o QAIRT SDK à parte (grátis, exige conta Qualcomm) — é esperado, não é bug.

### Como instalar

Cada imagem é dividida em partes (~1,5GB cada) pra caber no limite de tamanho de asset do GitHub — baixe **todas as partes da imagem que você quer** (não misture partes do Server com as do Desktop), mais os dois arquivos `SHA256SUMS-*.txt`, e então:

**Use o instalador interativo do seu sistema** (recomendado — confere os checksums, reconstrói a imagem, e grava, pedindo pra você confirmar o dispositivo de destino antes):
```bash
git clone https://github.com/rafaelwms/ubuntu-26.04.1-dragon-q6a.git
cd ubuntu-26.04.1-dragon-q6a
./install.sh       # Linux
./install_mac.sh   # macOS
```

**Ou na mão (Linux):**
```bash
sha256sum -c SHA256SUMS-parts.txt --ignore-missing
cat radxa-dragon-q6a_resolute_<server|desktop>.img.xz.part* > imagem.img.xz
sha256sum -c SHA256SUMS-full.txt --ignore-missing
xzcat imagem.img.xz | sudo dd of=/dev/SEU_DISPOSITIVO bs=4M status=progress conv=fsync
```

⚠️ Confira bem o dispositivo de destino com `lsblk` antes — isso apaga tudo nele.
