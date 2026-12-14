# 🛡️ Kali Linux + Whonix Gateway (Anonimato e Roteamento Tor)

Roteamento anônimo forçando **100% do tráfego do Kali Linux** pela **Rede Tor** através do **Whonix-Gateway**, evitando vazamentos de IP real e DNS.

![Arquitetura Kali Linux + Whonix Gateway](arquitetura.jpg)

---

## 🏗️ Arquitetura e Fluxo de Rede

O ambiente funciona com duas Máquinas Virtuais (VMs) isoladas, obrigando toda a comunicação da máquina de trabalho (**Kali Linux**) a passar por um roteador virtual dedicado (**Whonix-Gateway**):

```text
[ Kali Linux (VM) ] ──(Rede Interna: Whonix)──> [ Whonix-Gateway (VM) ] ──(NAT)──> [ Internet / Rede Tor ]
```

| Componente | Função no Ambiente | Configuração de Rede |
| :--- | :--- | :--- |
| **Kali Linux** | *Workstation VM* (máquina de trabalho sem saída direta) | **Adaptador 1:** Rede Interna (`Whonix`)<br>**IP:** `10.152.152.11` |
| **Whonix-Gateway** | Roteador isolado que força o tráfego para o Tor | **Adaptador 1:** NAT (saída externa)<br>**Adaptador 2:** Rede Interna (`Whonix`)<br>**IP Interno:** `10.152.152.10` |
| **Rede Tor** | Circuitos criptografados com múltiplos nós de salto | Oculta o IP real do host e anonimiza o tráfego |
| **Internet** | Destino externo | Enxerga apenas o IP de saída da rede Tor |

---

## 📥 Links Oficiais para Download

Antes de iniciar, baixe o virtualizador e as imagens oficiais das Máquinas Virtuais:

1. **VirtualBox:** [Página Oficial do Oracle VirtualBox](https://virtualbox.org)
2. **Whonix-Gateway (VirtualBox OVA):** [Página Oficial de Download do Whonix](https://www.whonix.org/wiki/VirtualBox) *(Ao importar o `.ova`, você pode desmarcar a `Whonix-Workstation` e importar apenas o `Whonix-Gateway`).*
3. **Kali Linux (Pre-built VM):** [Página Oficial de VMs do Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines) *(Selecione a opção **VirtualBox**).*

---

## 🚀 Fluxo de Configuração (Passo a Passo)

### 1️⃣ Primeiro: Instalar e Configurar o Whonix-Gateway

1. **Importar a VM:**
   * Abra o VirtualBox, vá em **Arquivo > Importar Appliance** (`Ctrl + I`) e selecione o arquivo `.ova` do Whonix. *(Opcional: desmarque a `Whonix-Workstation`).*
2. **Conferir as Interfaces de Rede:**
   * Abra **Configurações > Rede** da VM **Whonix-Gateway** e confirme os dois adaptadores:
     * **Adaptador 1:** Habilitado como **NAT** (`nat-saida-tor`, responsável pela saída externa).
     * **Adaptador 2:** Habilitado como **Rede Interna** com o nome `Whonix` (`rede-interna-whonix`, que recebe o tráfego do Kali e encaminha para o Tor).
3. **Iniciar o Gateway:**
   * Ligue a VM **Whonix-Gateway**, conclua o assistente inicial e aguarde a conexão com a **Rede Tor atingir 100%**.
   * *Nota:* O IP padrão do Whonix-Gateway na rede interna é `10.152.152.10`.

---

### 2️⃣ Segundo: Instalar e Configurar o Kali Linux

1. **Importar/Adicionar a VM:**
   * Extraia o arquivo `.7z` do Kali Linux e adicione o arquivo `.vbox` no VirtualBox (**Máquina > Adicionar** ou `Ctrl + A`).
2. **Conectar na Rede Interna:**
   * Abra **Configurações > Rede** da VM **Kali Linux**.
   * Em **Adaptador 1**, altere de *NAT* para **Rede Interna** (`Internal Network`) e selecione o nome `Whonix`.
   * *Importante:* Mantenha apenas este adaptador ativo (sem NAT direto no Kali).
3. **Configurar IP Estático, Gateway e DNS (`.10`):**
   * Ligue o Kali Linux (credenciais padrão: usuário `kali` / senha `kali`).
   * Como a rede interna não entrega IP automático por padrão, configure o IP manualmente escolhendo **uma** das opções abaixo:

   * **Opção A — Via Interface Gráfica (Gerenciador de Rede):**
     * Clique no ícone de rede no canto superior direito > **Editar Conexões** > **Wired connection 1** > aba **Configurações IPv4**:
       * **Método:** Manual
       * **Endereço IP:** `10.152.152.11`
       * **Máscara de Sub-rede:** `255.255.192.0`
       * **Gateway:** `10.152.152.10`
       * **Servidores DNS:** `10.152.152.10`
     * Salve e reinicie a rede (`sudo systemctl restart NetworkManager`).

   * **Opção B — Via Terminal (`nmcli`):**
     ```bash
     sudo nmcli con mod "Wired connection 1" ipv4.addresses 10.152.152.11/18 ipv4.gateway 10.152.152.10 ipv4.dns 10.152.152.10 ipv4.method manual
     sudo nmcli con up "Wired connection 1"
     ```

---

### 3️⃣ Terceiro: Instalar o Tor Browser no Kali Linux ( NÃO É NECESSÁRIO, PODE USAR O FIREFOX)

Com o Kali já roteando pela rede interna do Whonix-Gateway, instale e execute o instalador oficial do **Tor Browser**:

```bash
sudo apt update && sudo apt install -y torbrowser-launcher
torbrowser-launcher
```

*(Ele fará o download e a verificação automática da versão mais recente do Tor Browser).*

---

## ✅ Validação e Testes

Para confirmar que o isolamento está ativo e sem vazamentos de IP ou DNS:

1. **Teste de IP via Terminal:**
   ```bash
   curl https://torproject.org
   ```
   *A saída deve retornar `"IsTor":true` junto com um IP de saída da rede Tor.*

2. **Teste no Navegador:**
   * Abra o **Tor Browser** e acesse [check.torproject.org](https://torproject.org) para confirmar que sua navegação está protegida.

---

## 🛡️ Defesa em Camadas (Boas Práticas)

* ✅ **Ordem de inicialização:** Sempre inicie o `Whonix-Gateway` primeiro e aguarde a conexão Tor estabilizar antes de ligar o Kali Linux.
* ✅ **100% tráfego via Tor:** Todo pacote enviado pelo Kali passa obrigatoriamente pelo gateway `10.152.152.10`.
* ✅ **Sem IP real exposto:** O destino final na internet registra somente o nó de saída da rede Tor.
* ✅ **Isolamento entre VMs:** O Kali não possui acesso direto à placa de rede física nem ao roteador local.
* ✅ **DNS forçado no Gateway:** Evita vazamentos de consultas DNS (*DNS Leaks*) fora do túnel criptografado.
* ✅ **Sem NAT direto no Kali:** Nunca adicione uma segunda placa de rede em modo *NAT* ou *Bridge* no Kali neste ambiente.
* ✅ **Senhas padrão alteradas:** Altere imediatamente as credenciais padrão no Kali (`passwd`) e no Whonix-Gateway (`sudo passwd user`).
