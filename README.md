# 🛡️ Kali Linux + Whonix Gateway (Anonimato e Roteamento Tor)

![Arquitetura Kali Linux + Whonix Gateway](arquitetura.jpg)


Guia prático para configurar o **Kali Linux** roteando 100% do seu tráfego de rede através do **Whonix-Gateway** na rede Tor, evitando vazamentos de IP real e DNS.

---

## 🏗️ Arquitetura de Rede

O ambiente funciona com duas Máquinas Virtuais (VMs) isoladas:

```text
[ Kali Linux (VM) ] ──(Rede Interna: Whonix)──> [ Whonix-Gateway (VM) ] ──(NAT)──> [ Internet / Rede Tor ]
```

* **Adaptador NAT (Whonix-Gateway):** Conecta a VM à internet externa do host.
* **Adaptador Rede Interna (Whonix-Gateway & Kali):** Cria uma rede privada (`Whonix`) onde o Kali envia todo o tráfego exclusivamente para o Gateway.

---

## 📥 Links Oficiais para Download

Antes de iniciar, baixe o virtualizador (ex: VirtualBox) e as imagens oficiais das máquinas virtuais:

1. **Whonix (VirtualBox OVA):** [Página Oficial de Download do Whonix](https://www.whonix.org/wiki/VirtualBox) *(Ao importar o arquivo `.ova`, ele criará o `Whonix-Gateway` e a `Whonix-Workstation` — você precisará apenas do Gateway).*
2. **Kali Linux (Pre-built VM):** [Página Oficial de VMs do Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines) *(Selecione a opção **VirtualBox**).*

---

## 🚀 Passo a Passo de Configuração

### 1️⃣ Primeiro: Instalar e Configurar o Whonix-Gateway

1. **Importar a VM:**
   * Abra o VirtualBox e vá em **Arquivo > Importar Appliance** (`Ctrl + I`).
   * Selecione o arquivo `.ova` do Whonix baixado. *(Opcional: desmarque a `Whonix-Workstation` se quiser importar apenas o `Whonix-Gateway`).*
2. **Conferir as Interfaces de Rede:**
   * Vá em **Configurações > Rede** da VM **Whonix-Gateway**:
     * **Adaptador 1:** Habilitado como **NAT** *(responsável pela saída externa)*.
     * **Adaptador 2:** Habilitado como **Rede Interna** com o nome `Whonix` *(recebe o tráfego do Kali e encaminha para a rede Tor)*.
3. **Iniciar o Gateway:**
   * Ligue a VM **Whonix-Gateway**.
   * Conclua o assistente inicial de configuração e aguarde a conexão com a rede Tor atingir **100%**.
   * *Nota:* O IP padrão do Whonix-Gateway na rede interna é `10.152.152.10`.

---

### 2️⃣ Segundo: Instalar e Configurar o Kali Linux

1. **Importar/Adicionar a VM:**
   * Extraia o arquivo `.7z` da VM do Kali Linux.
   * No VirtualBox, clique em **Adicionar** (`Ctrl + A`) e selecione o arquivo `.vbox` extraído.
2. **Conectar na Rede Interna:**
   * Vá em **Configurações > Rede** da VM **Kali Linux**.
   * Em **Adaptador 1**, altere de *NAT* para **Rede Interna** (`Internal Network`) e selecione o nome `Whonix`.
3. **Configurar IP Estático, Gateway e DNS no Kali:**
   * Ligue o Kali Linux (credenciais padrão: usuário `kali` / senha `kali`).
   * Como a rede interna não entrega IP automático para o Kali por padrão, configure o IP manualmente:
   * Abra o **Gerenciador de Rede** (ícone de rede no canto superior direito) > **Editar Conexões** > **Wired connection 1** > aba **Configurações IPv4**:
     * **Método:** Manual
     * **Endereço IP:** `10.152.152.11`
     * **Máscara de Sub-rede:** `255.255.192.0`
     * **Gateway:** `10.152.152.10`
     * **Servidores DNS:** `10.152.152.10`
   * Salve e reinicie a interface de rede (ou execute `sudo systemctl restart NetworkManager` no terminal).

---

### 3️⃣ Terceiro: Instalar o Tor Browser no Kali Linux

Com o Kali já roteando pela rede interna do Whonix, instale o **Tor Browser** pelo terminal:

```bash
sudo apt update
sudo apt install -y torbrowser-launcher
```

Após a instalação, inicie o instalador gráfico do navegador:

```bash
torbrowser-launcher
```

*(Ele fará o download e a verificação automática da versão mais recente do Tor Browser).*

---

## ✅ Validação e Testes

Para garantir que o isolamento está funcionando sem vazamentos:

1. **Teste de IP via Terminal:**
   ```bash
   curl https://torproject.org
   ```
   *A saída deve retornar `"IsTor":true` junto com um IP de saída da rede Tor.*
2. **Teste no Navegador:**
   * Abra o **Tor Browser** e acesse [check.torproject.org](https://torproject.org) para confirmar a conexão.

---

## ⚠️ Boas Práticas de Segurança

* **Sempre inicie o `Whonix-Gateway` primeiro** e aguarde a conexão Tor estabilizar antes de ligar o Kali Linux.
* Nunca adicione uma segunda placa de rede em modo *NAT* ou *Bridge* na VM do Kali enquanto estiver usando este setup, para evitar vazamento de tráfego fora do túnel Tor.
* Lembre-se de alterar a senha padrão do Kali (`passwd`) e do Whonix-Gateway (`sudo passwd user`).

# 🛡️ Kali + Whonix Gateway

Roteamento anônimo forçando **100% do tráfego do Kali Linux** pela **Rede Tor** através do **Whonix-Gateway**, sem vazamento de IP real ou DNS.

![Arquitetura Kali Linux + Whonix Gateway](arquitetura.jpg)

---

## 🏗️ Arquitetura e Fluxo de Rede

O ambiente isola completamente a máquina de trabalho (**Kali Linux**) da internet externa, obrigando toda a comunicação a passar por um roteador virtual dedicado (**Whonix-Gateway**).

| Componente | Função no Ambiente | Configuração de Rede |
| :--- | :--- | :--- |
| **Kali Linux** | *Workstation VM* (máquina de trabalho sem saída direta) | **Adaptador 1:** Rede Interna (`Whonix`)<br>**IP:** `10.152.152.11` |
| **Whonix-Gateway** | Roteador isolado que força o tráfego para o Tor | **Adaptador 1:** NAT (saída externa)<br>**Adaptador 2:** Rede Interna (`Whonix`)<br>**IP Interno:** `10.152.152.10` |
| **Rede Tor** | Circuitos criptografados com múltiplos nós de salto | Oculta o IP real do host e anonimiza o tráfego |
| **Internet** | Destino externo | Enxerga apenas o IP de saída da rede Tor |

---

## 📥 Links Oficiais para Download

Antes de começar, baixe o virtualizador e as imagens oficiais das Máquinas Virtuais:

* **VirtualBox:** [Download Oracle VirtualBox](https://virtualbox.org)
* **Whonix-Gateway (OVA):** [Download Whonix para VirtualBox](https://whonix.org) *(Ao importar o `.ova`, você pode desmarcar a `Whonix-Workstation` e importar apenas o `Whonix-Gateway`).*
* **Kali Linux (VM):** [Download Kali Linux Virtual Machines](https://kali.org) *(Baixe a versão pré-construída para **VirtualBox**).*

---

## 🚀 Fluxo de Configuração (Passo a Passo)

### 1️⃣ Iniciar o Whonix-Gateway (Conectar 100% à rede Tor primeiro)

1. No VirtualBox, vá em **Arquivo > Importar Appliance** (`Ctrl + I`) e importe o arquivo `.ova` do Whonix.
2. Abra as **Configurações > Rede** da VM **Whonix-Gateway** e confirme os dois adaptadores:
   * **Adaptador 1:** Habilitado como **NAT** (`nat-saida-tor`).
   * **Adaptador 2:** Habilitado como **Rede Interna** com o nome `Whonix` (`rede-interna-whonix`).
3. Inicie a VM **Whonix-Gateway**, conclua a configuração inicial na tela e aguarde a conexão com a **Rede Tor atingir 100%**.

---

### 2️⃣ Configurar Rede no Kali Linux (IP manual, Gateway e DNS `.10`)

1. Extraia o arquivo `.7z` do Kali Linux e adicione o arquivo `.vbox` no VirtualBox (**Máquina > Adicionar** ou `Ctrl + A`).
2. Abra as **Configurações > Rede** da VM **Kali Linux**:
   * **Adaptador 1:** Altere de *NAT* para **Rede Interna** (`Internal Network`) e selecione o nome `Whonix`.
   * *Importante:* Mantenha apenas este adaptador ativo (sem NAT direto no Kali).
3. Inicie o Kali Linux (usuário padrão: `kali` / senha: `kali`).
4. Configure o IP estático manualmente via **Gerenciador de Rede** (ícone no canto superior direito > **Editar Conexões** > **Wired connection 1** > **Configurações IPv4** > **Método: Manual**) ou via terminal:

```bash
sudo nmcli con mod "Wired connection 1" ipv4.addresses 10.152.152.11/18 ipv4.gateway 10.152.152.10 ipv4.dns 10.152.152.10 ipv4.method manual
sudo nmcli con up "Wired connection 1"
```

---

### 3️⃣ Instalar o Tor Browser e Validar Anonimato

Com o Kali conectado à rede interna do Whonix-Gateway, instale e inicie o **Tor Browser**:

```bash
sudo apt update && sudo apt install -y torbrowser-launcher
torbrowser-launcher
```

#### Testes de Validação (IP e DNS Leak)
* **Pelo Terminal:** Verifique se a saída confirma o uso da rede Tor:
  ```bash
  curl https://torproject.org
  ```
  *(O resultado esperado é `"IsTor":true`).*
* **Pelo Navegador:** Abra o **Tor Browser** e acesse [check.torproject.org](https://torproject.org) para confirmar que sua navegação está protegida.

---

## 🛡️ Defesa em Camadas (Boas Práticas)

* ✅ **100% tráfego via Tor:** Todo pacote enviado pelo Kali passa obrigatoriamente pelo gateway `10.152.152.10`.
* ✅ **Sem IP real exposto:** O destino final na internet registra somente o nó de saída da rede Tor.
* ✅ **Isolamento entre VMs:** O Kali não possui acesso direto à placa de rede física nem ao roteador local.
* ✅ **DNS forçado no Gateway:** Evita vazamentos de consultas DNS (*DNS Leaks*) fora do túnel criptografado.
* ✅ **Sem NAT direto no Kali:** Reduz o risco de falha humana ou vazamento acidental de tráfego.
* ✅ **Senhas padrão alteradas:** Altere imediatamente as credenciais padrão no Kali (`passwd`) e no Whonix-Gateway (`sudo passwd user`).

