# Peripherical Sharing

![Linux](https://img.shields.io/badge/Linux-Arch%20%7C%20Ubuntu%20%7C%20Fedora-FCC624?style=flat-square&logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%7C%20Intel-000000?style=flat-square&logo=apple&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-Daemon%20%26%20CLI-DEA584?style=flat-square&logo=rust&logoColor=black)
![Security](https://img.shields.io/badge/Security-TLS%20%2B%20Fingerprint-0A7E8C?style=flat-square&logo=lock&logoColor=white)
![Distribution](https://img.shields.io/badge/Homebrew-Formula%20Available-FBB040?style=flat-square&logo=homebrew&logoColor=black)

Aplicação de baixa latência para compartilhamento bidirecional de teclado e mouse entre computadores (**Linux ⇄ macOS**) na mesma rede local (Wi-Fi/LAN), com descoberta automática, criptografia TLS e execução nativa em segundo plano.

> **Por que este projeto existe?** Alternar entre um ambiente Linux e um Mac na mesma mesa normalmente exige hardware adicional (switches KVM) ou soluções com trocas acidentais de cursor pelas bordas da tela. O **Peripherical Sharing** resolve isso com controle exclusivo por atalho global, segurança ponta a ponta e *failsafe* automático de desconexão.

---

## Demo

https://github.com/user-attachments/assets/2d45ea68-37a2-42cb-a323-3e205dd32f5b

---

## Principais Recursos

* **Compatibilidade Bidirecional Real:** Suporta **Linux ⇄ Linux** (Arch, Ubuntu, Fedora, etc.), **macOS ⇄ macOS** (Apple Silicon M1–M4 e Intel) e **Linux ⇄ macOS**.
* **Zero-Config Discovery:** Descoberta automática de dispositivos na LAN via **UDP (`53318`)**, eliminando a necessidade de digitar IPs ou configurar Avahi/Bonjour manualmente.
* **Comunicação Segura:** Pareamento autenticado via **TLS (TCP `53319`)** com validação de código *fingerprint* de 8 caracteres.
* **Alternância Intencional (Sem Bordas):** Troca de periféricos acionada exclusivamente por atalho global (`Super + Ctrl + P` no Linux / `Cmd + Ctrl + P` no macOS), evitando desvios acidentais de mouse.
* **Failsafe Automático:** Em caso de queda de rede ou desconexão do host remoto, o controle de teclado e mouse retorna imediatamente para a máquina local.
* **Integração Nativa com o Sistema:**
  * **Daemons em background:** `systemd` no Linux (`peripherical-sharingd`) e `launchd` / `brew services` no macOS.
  * **Notificações nativas:** `notify-send` / `swaync` no Linux e AppleScript Notification Center no macOS.

---

## Arquitetura & Decisões Técnicas

O projeto é dividido em componentes desacoplados para garantir baixa latência e estabilidade mesmo após o fechamento da interface gráfica:

| Componente | Responsabilidade | Detalhes |
| :--- | :--- | :--- |
| **Daemon (`peripherical-sharingd`)** | Captura/injeção de eventos, rede e TLS | Roda como serviço de sistema (`systemd` / `launchd`), mantendo a conexão ativa em background. |
| **CLI (`peripherical-sharing-ctl`)** | Controle e pareamento *headless* | Permite listar hosts descobertos, iniciar pareamento e aceitar conexões sem abrir a GUI. |
| **Descoberta LAN** | Broadcast/Multicast local | Porta **UDP `53318`** para anúncio e detecção de pares na sub-rede. |
| **Transporte Seguro** | Streaming de eventos de input | Porta **TCP `53319`** protegida com TLS e verificação de *fingerprint*. |
| **Empacotamento** | Distribuição simplificada | Fórmula **Homebrew** pronta para macOS e **Makefile** automatizado (incluindo regras de `ufw`) para Arch Linux. |

---

## Instalação

### macOS (via Homebrew — Recomendado)

Você pode instalar diretamente a partir da fórmula incluída no repositório:

```bash
# Método automático via Makefile
make brew-install

# Ou diretamente pelo Homebrew
brew install "$PWD/Formula/peripherical-sharing.rb"
