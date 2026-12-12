# UPStation UART RP2040

Adaptador USB–UART para diagnóstico de consoles com Raspberry Pi Pico (RP2040). Firmware de referência baseado no Raspberry Pi Debug Probe v2.3.1, com modificação para comunicação UART sem dependência de DTR (no-DTR).

## Download

**[Baixar debugprobe_v2.3.1_nodtr.uf2](https://raw.githubusercontent.com/lucasmelo735-lgtm/uart-rp2040/main/firmware/debugprobe_v2.3.1_nodtr.uf2)** — 104 KiB.

Imagem original fornecida pelo técnico responsável, previamente testada em bancada com PS5 e Console Service Tool. O arquivo foi preservado sem recompilação ou alteração. Verificação estrutural: 208 blocos UF2, identificação de família RP2040 0xe48bff56. A modificação não foi reconstruída a partir do código-fonte e não foi submetida a novos testes físicos nesta publicação.

## Gravação

1. Desconecte o Pico do USB e do console.
2. Pressione BOOTSEL enquanto conecta o USB ao computador.
3. Solte BOOTSEL quando a unidade RPI-RP2 aparecer.
4. Copie o arquivo UF2 para a unidade. O Pico reinicia automaticamente.
5. Identifique a nova porta serial e selecione-a no software de diagnóstico.

## Pinagem validada — Raspberry Pi Pico (RP2040)

| Sinal | GPIO | Pino físico | Destino |
| --- | --- | --- | --- |
| TX | GP4 | 6 | RX do alvo |
| RX | GP5 | 7 | TX do alvo |
| GND | GND | 8 (ou outro GND) | GND do alvo |

Configuração de referência PS5: 115200 baud, 8N1, níveis lógicos de 3,3 V. Confira o nível lógico e os pads da placa específica antes de conectar. Não aplique 5 V nos GPIO, nem alimente o console pelo Pico. Use conversão de nível quando necessária. Não confundir com firmware de termopares HR6000 ou Xbox POST.

## Integridade

SHA-256: `27ec6a74a01c6d775347de3adfa51b07e74864fb84309a538cae81c000f229d8`.

Veja `firmware/SHA256SUMS` para conferência.

## Origem e licenças

Este firmware é uma versão modificada do [Raspberry Pi Debug Probe v2.3.1](https://github.com/raspberrypi/debugprobe/tree/debugprobe-v2.3.1), não um firmware integralmente desenvolvido pela UPStation nem uma versão oficial Raspberry Pi. O projeto original utiliza licença MIT salvo indicação em arquivos individuais. Veja `LICENSE` e `THIRD_PARTY.md`. O código-fonte exato da modificação no-DTR ainda não foi recuperado; o código original está no repositório upstream. Não há alegação de build reproduzível desta imagem.
