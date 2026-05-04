# odin4 Wiki

## Visão Geral

**odin4** é uma ferramenta moderna e de código aberto para flash de firmware Samsung, projetada especificamente para ambientes Linux. Ela oferece uma implementação limpa, correta e robusta do protocolo USB Thor, proporcionando uma alternativa confiável para manutenção de dispositivos Samsung e fluxos de trabalho de desenvolvimento no Linux.

O projeto foca em:

*   **Comportamento Correto do Protocolo**: Adesão às especificações do protocolo USB Thor para comunicação confiável.
*   **Validação Robusta**: Verificações abrangentes antes do flash para prevenir brick de dispositivos ou corrupção de dados.
*   **Registro Estruturado (Logging)**: Logs detalhados e organizados para facilitar a depuração e a supervisão operacional.
*   **Lógica de Flash Determinística e Segura**: Garantindo operações de flash previsíveis e seguras.
*   **Código C++ Limpo e Manutenível**: Uma base de código bem estruturada que é fácil de entender, estender e manter.

### Por que odin4?

*   Funciona nativamente no Linux (não requer Wine)
*   Código aberto e auditável
*   Sistema de validação mais seguro
*   Melhores ferramentas de logging e depuração

## Principais Recursos

odin4 oferece um conjunto abrangente de recursos para flash de dispositivos Samsung:

*   **Detecção de Modo Download Samsung**: Detecção automática de dispositivos em Modo Download via `libusb`.
*   **Implementação Nativa do Protocolo Thor**: Uma implementação personalizada e nativa do protocolo Thor para flash eficiente e preciso.
*   **Recuperação e Análise Automática de PIT**: Recupera e analisa automaticamente os dados da Tabela de Informações de Partição (PIT) dos dispositivos.
*   **Validação Estrita de Partição**: Garante que as partições do firmware correspondam ao PIT do dispositivo, prevenindo incompatibilidades.
*   **Suporte para Pacotes de Firmware Samsung Padrão**: Compatível com componentes de firmware comuns:
    *   **BL** (Bootloader)
    *   **AP** (Application Processor)
    *   **CP** (Modem/Phone)
    *   **CSC** (Consumer Software Customization)
    *   **UMS** (USB Mass Storage - menos comum em dispositivos modernos)
*   **Verificação de Integridade `.tar.md5`**: Verifica a integridade de arquivos de firmware `.tar.md5` usando **Crypto++**.
*   **Suporte a Flash por Streaming**: Flash eficiente para vários tipos de imagem:
    *   Imagens raw
    *   **Imagens compactadas com LZ4** (para transferências mais rápidas)
*   **Relatório de Progresso de Flash por Arquivo**: Fornece progresso detalhado para cada arquivo sendo flashado.
*   **Estatísticas de Transferência**: Exibe estatísticas em tempo real, incluindo tamanho, tempo decorrido e velocidade média.
*   **Arquivo de Log Persistente**: Gera um arquivo `odin4.log` para análise pós-operação e depuração.
*   **Flash Sequencial de Múltiplos Dispositivos**: Suporta flash de múltiplos dispositivos sequencialmente quando nenhum dispositivo específico é alvo com `-d`.
*   **Modo Dry-run Seguro**: A opção `--check-only` permite a validação de PIT e arquivos sem realizar qualquer flash real, garantindo segurança.

## Segurança e Validação

odin4 prioriza a segurança do dispositivo, aplicando verificações rigorosas antes de qualquer operação de escrita:

*   **Verificação de Integridade do Firmware**: Garante que o firmware não esteja corrompido ou adulterado.
*   **Validação do Nome da Partição contra PIT**: Previne o flash de partições incorretas em locais errados.
*   **Verificação de Compatibilidade do Modelo do Dispositivo**: Verifica se o firmware é compatível com o modelo do dispositivo conectado.
*   **Fluxo de Controle de Flash Explícito**: Requer comandos claros para o flash, reduzindo operações acidentais.
*   **Execução Opcional de Dry-run**: Permite aos usuários simular o processo de flash para validação sem riscos.

A ferramenta é projetada para ser não destrutiva e evita explicitamente operações de alto risco, como apagamento de NAND ou reparticionamento forçado, que poderiam levar a danos irreversíveis ao dispositivo.

## Primeiros Passos

Para usar o odin4, você precisará compilá-lo a partir do código-fonte em seu sistema Linux.

### Dependências

Certifique-se de ter os seguintes pacotes instalados em seu sistema:

```shell
sudo apt-get update
sudo apt-get install -y cmake ninja-build zip make pkg-config g++ libusb-1.0-0-dev libcrypto++-dev
```

### Compilando a partir do Código-Fonte

1.  **Clone o repositório**:
    
    ```shell
    git clone https://github.com/Llucs/odin4.git
    cd odin4
    ```
    
2.  **Compile o projeto**:
    
    ```shell
    cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
    cmake --build build --parallel $(nproc)
    ```
    
Após a compilação bem-sucedida, o executável `odin4` estará localizado no diretório `build/`.

## Uso

A ferramenta `odin4` é operada via linha de comando. Aqui estão as opções disponíveis e exemplos de uso comuns.

### Opções de Linha de Comando

```
Usage: odin4 [options]
Samsung firmware flashing tool for Linux. Version: x.x.x-abcdefg

Options:
  -h                  Show this help message
  -v                  Show version
  -w                  Show license
  -l                  List detected Download Mode devices
  -d <path>            Select a specific USB device path (e.g. /dev/bus/usb/001/002)
  -b <file>            Bootloader archive (.tar or .tar.md5)
  -a <file>            AP archive (.tar or .tar.md5)
  -c <file>            CP archive (.tar or .tar.md5)
  -s <file>            CSC archive (.tar or .tar.md5)
  -u <file>            UMS archive (.tar or .tar.md5)
  --check-only         Validate PIT + archives and exit without flashing
  --allow-unknown      Allow archive entries without a PIT match (disabled by default)
  --reboot             Reboot device after flashing
  --redownload         Reboot into download mode if supported

Logging:
  --quiet              Only print errors
  --verbose            More detailed logs
  --debug              Debug logs (includes USB packet hexdumps)

USB selection overrides (optional):
  --vid <hex>          Override USB vendor ID (hex, e.g. 04e8)
  --pid <hex>          Override USB product ID (hex)
  --usb-interface <n>  Force a specific USB interface number
```

### Exemplos

*   **Listar dispositivos em Modo Download**:
    
    ```shell
    ./build/odin4 -l
    ```
    
*   **Flash de firmware (todos os componentes)**:
    
    ```shell
    ./build/odin4 \ 
      -b BL_XXXX.tar.md5 \ 
      -a AP_XXXX.tar.md5 \ 
      -c CP_XXXX.tar.md5 \ 
      -s CSC_XXXX.tar.md5
    ```
    
*   **Flash de um dispositivo específico com componentes selecionados**:
    
    ```shell
    ./build/odin4 -d /dev/bus/usb/001/002 \ 
      -b BL_XXXX.tar.md5 \ 
      -a AP_XXXX.tar.md5
    ```
    
*   **Realizar um dry-run (somente validação)**:
    
    ```shell
    ./build/odin4 --check-only \ 
      -b BL_XXXX.tar.md5 \ 
      -a AP_XXXX.tar.md5
    ```
    
*   **Reiniciar dispositivo após o flash**:
    
    ```shell
    ./build/odin4 --reboot \ 
      -b BL_XXXX.tar.md5 \ 
      -a AP_XXXX.tar.md5
    ```

## Permissões USB no Linux

Se o odin4 reportar `LIBUSB_ERROR_ACCESS` durante a operação, isso indica um problema de permissão ao acessar dispositivos USB. Para resolver isso, você precisa instalar a regra udev fornecida com este repositório:

1.  **Copie a regra udev**: Copie `udev/60-odin4.rules` para `/etc/udev/rules.d/60-odin4.rules`.
    
    ```shell
    sudo cp udev/60-odin4.rules /etc/udev/rules.d/60-odin4.rules
    ```
    
2.  **Recarregue as regras udev**: Informe ao sistema sobre a nova regra.
    
    ```shell
    sudo udevadm control --reload-rules
    sudo udevadm trigger
    ```
    
3.  **Reconecte seu dispositivo**: Desconecte e reconecte seu dispositivo Samsung (em Modo Download) para aplicar as novas permissões.

Esta regra visa especificamente IDs de Fornecedor USB (`04e8`) e IDs de Produto (`6601`, `685d`, `68c3`) conhecidos do Modo Download da Samsung para conceder as permissões necessárias.
