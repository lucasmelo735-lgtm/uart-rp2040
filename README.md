# UPStation UART RP2040

Interface USB–UART para diagnóstico eletrônico de consoles, baseada no Raspberry Pi Pico (RP2040).

## Estado do projeto

Repositório inicializado. O código-fonte original e o firmware UF2 ainda não foram importados. Não há uma versão para download neste repositório por enquanto.

## Configuração de referência já testada: PS5

Adaptador USB–UART com níveis lógicos de 3,3 V, usando uma versão modificada do Raspberry Pi Debug Probe v2.3.1, sem dependência de DTR.

| Sinal | Raspberry Pi Pico | Pino físico | Destino |
| --- | --- | --- | --- |
| TX | GP4 | 6 | RX do alvo |
| RX | GP5 | 7 | TX do alvo |
| GND | GND | 8 (ou outro GND) | GND do alvo |

Parâmetros de referência: 115200 baud, 8N1. A pinagem refere-se ao firmware testado, não a qualquer firmware para Pico. Verifique a tensão lógica do alvo antes de conectar; não aplique 5 V aos GPIO do RP2040. Não conecte a alimentação do Pico à placa do console.

## Referência de firmware

- Raspberry Pi Debug Probe: https://github.com/raspberrypi/debugprobe
- A versão modificada utilizada na bancada deve ser recuperada antes de publicar uma release. A versão upstream não é apresentada como substituta validada.

## Organização prevista

- `firmware/`: código-fonte e instruções de compilação.
- `docs/`: pinagem, instalação e testes.
- GitHub Releases: imagens UF2 e notas de versão, após recuperação ou validação.

Projeto independente das ferramentas Xbox POST Inspector e Console Inspector.
