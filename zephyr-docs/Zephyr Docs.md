# Dando Partida (Instalação)

**Dependências Necessárias (Linux):**

| Nome                 | Versão Mínima | Link                        |
| -------------------- | ------------- | --------------------------- |
| CMake                | 3.20.5        | https://cmake.org/          |
| Python               | 3.10          | https://www.python.org/     |
| Device Tree Compiler | 1.4.6         | https://www.devicetree.org/ |
Além destas 3 dependências, o Zephyr utiliza outras indiretamente, que já vêm inclusas por padrão no Ubunto, mas não no Fedora e outras distribuições, são estas:
- ninja-build
- gperf 
	- (Gerador de funções hash perfeitas, utilizado em compiladores)
- dfu-util (Device Firmware Util)
- wget
- which
- pip ou pip3 
- python3-tkinter
- xz (winrar do linux)
- file
- python3-devel
- SDL2-devel

No Fedora todas elas podem ser instaladas com este comando:
```Bash
sudo dnf group install "Development Tools" "C Development Tools and Libraries"
sudo dnf install cmake ninja-build gperf dfu-util dtc wget which \
  python3-pip python3-tkinter xz file python3-devel SDL2-devel
```

**Instalando o Zephyr SDK:**
O ZephyrSDK contém uma série de programas como compiladores, binutils, depuradores, headers, sysroots e alguns outros programas auxiliares que servem para compilar, linkar e depurar código para as diversas placas suportadas pelo Zephyr.
Para instalar, basta rodar:
```Bash
wget https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.4/zephyr-sdk-0.17.4_linux-x86_64.tar.xz
wget -O - https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.4/sha256.sum | shasum --check --ignore-missing
```
>Observação: mudar a versão (onde está escrito 0.17.4) para a versão desejada, o mesmo serve para a arquitetura (onde está x86_64).

Depois de instalar, basta descompactar o arquivo com `tar xvf zephyr-sdk-0.17.4_linux-x86_64.tar.xz`.
> Preferencialmente em `$HOST` ou `$HOST/.local`

O próximo e último passo com o ZephyrSDK, é executar (dentro da pasta `zephyr-sdk-0.17.4_linux-x86_64/`) o install.sh
Este comando irá criar (somente durante esta sessão) uma variável de ambiente `ZEPHYR_SDK_INSTALL_DIR`.
Futuramente, esta variável será utilizada para identificar o ZephyrSDK e "puxar" dele as ferramentas necessárias para fazer a build do projeto.

**Instalando o código fonte do Zephyr e Dependências Python**
Neste passo precisamos instalar o west e fazer uma cópia do código fonte do Zephyr. Isso pode ser feito de 2 maneiras:
1. Instalar o West diretamente com o pip/pip3 (global) e depois clonar do repositório oficial o código fonte do Zephyr.
2. Ou criar um ambiente virtual (venv), instalar o west localmente usando o pip3 e depois clonar o repositório através do west. Vejamos:
```zsh
python3 -m venv ~/Zephyr/.venv #Cria o venv
source ~/Zephyr/.venv/bin/activate #Ativa o venv
pip3 install west #Instala o west localmente dentro do venv

west init ~/Zephyr/ #Inicializa o west dentro da pasta que queremos utilizar
cd ~/Zephyr/ 
west update 

west zephyr-export #Exporta um pacote Zephyr-CMake
west packages pip3 --install
```

**Build**
Nosso último passo é fazer a build do projeto com o ZephyrSDK e o West e lançar para 
Primeiramente, precisamos estar no mesmo diretório em que estão os códigos, no nosso caso (samples de teste do próprio Zephyr) iremos para `~/Zephyr/zephyr/samples/basic/nomeDoSample`.
Dentro da pasta executamos a build:
```Zsh
west build -p always -b esp32-devkitc /samples/basic/hello-world
```
> No esp32 é necessário especificar para qual núcleo será compilado o programa
> Basta substituir esp32-devkitc por esp32-devkitc/esp32/procpu ou esp32-devkitc/esp32/appcpu 

Em seguida, conectamos a placa ao pc e executamos:
```Zsh
west flash
```
> No caso do esp32, é necessário ter o SDK "ESP-IDF" instalado e com as variáveis de sistemas ativas na mesma sessão. O flash irá buscar pelas variáveis de sistema do ESP-IDF.
> Além disso, a porta em que o esp32 está conectada deve estar com permissões para execução.


Observação: 
- É MUITO importante organizar as permissões das variáveis de sistema, tanto do ZephyrSDK quanto do ESP-IDF. 
- Também é recomendado criar um venv python na pasta do Zephyr (que foi clonada do repositório oficial), pois o projeto tem muitas dependências que são vitais.
- Utilizando linux, é bastante comum enfrentar problemas causados pela ausência de permissão das portas USB, o que pode ser resolvido com um `chmod` na porta USB utilzada.
- Existe a possibilidade de haver uma diacronia entre a taxa de transmissão dos dados pela porta USB e a taxa de transmissão do fio (que conecta o computador à placa), conhecido como baudrate.


