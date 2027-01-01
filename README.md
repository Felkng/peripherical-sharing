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
```

Caso prefira registrar um Tap local:
```bash
brew tap-new local/peripherical-sharing
cp Formula/peripherical-sharing.rb "$(brew --repository local/peripherical-sharing)/Formula/"
brew install local/peripherical-sharing/peripherical-sharing
```

**Gerenciando o serviço em segundo plano:**
```bash
brew services start peripherical-sharing    # iniciar
brew services restart peripherical-sharing  # reiniciar
brew services stop peripherical-sharing     # parar
```

<details>
<summary><b>Instalação Manual no macOS (via Makefile)</b></summary>

```bash
make macos-deps     # instala dependências (rust, node, pnpm)
make macos-install  # compila, instala em /usr/local/bin e registra o LaunchAgent
```
</details>

> **Permissão de Acessibilidade no macOS:** Para capturar atalhos globais e sintetizar eventos de teclado/mouse, acesse **Ajustes do Sistema → Privacidade e Segurança → Acessibilidade**, clique em `+`, adicione `/usr/local/bin/peripherical-sharingd` (ou `$(brew --prefix)/bin/peripherical-sharingd`) e ative a chave.

---

### Arch Linux

Um único comando instala dependências ausentes, compila e instala o pacote, ativa os serviços no boot e libera as portas locais no `ufw` (se instalado):

```bash
make install
```

Para redes com faixa de IP diferente do padrão (`192.168.1.0/24`):
```bash
make install LAN_SUBNET=192.168.0.0/24
```

Para atualizar para a versão mais recente:
```bash
make update
```

---

## Como Usar

1. **Inicie o daemon** nas duas máquinas:
   * macOS: `brew services start peripherical-sharing`
   * Linux: `sudo systemctl start peripherical-sharingd`
2. **Faça o pareamento inicial:**
   * **Via GUI:** Na aba **Rede Local**, clique em **Parear** na máquina de origem e em **Aceitar e Salvar** na máquina de destino.
   * **Via CLI** (útil em instalações *headless* ou via Homebrew):
     ```bash
     peripherical-sharing-ctl status             # lista hosts descobertos e o device_id
     peripherical-sharing-ctl pair <device_id>   # envia pedido de pareamento
     peripherical-sharing-ctl accept             # aceita no computador de destino
     ```
3. **Pronto!** A interface pode ser fechada — a conexão permanece ativa em segundo plano.
4. **Alterne o controle** usando o atalho global (pressione novamente para retornar):
   * Linux: **`Super + Ctrl + P`**
   * macOS: **`Cmd + Ctrl + P`**

---

## Próximos Passos / Roadmap

- [ ] Suporte a compartilhamento de área de transferência (*clipboard sync*) criptografado.
- [ ] Métricas de latência (RTT) em tempo real via `peripherical-sharing-ctl status`.
- [ ] Pacote AUR para instalação direta no Arch Linux (`yay -S peripherical-sharing`).

---

Desenvolvido por [Felipe Ferreira (Felkng)](https://github.com/Felkng).
