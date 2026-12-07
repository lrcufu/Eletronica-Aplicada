# Projetos de Eletrônica com Microcontroladores

Repositório de **Iniciação Científica** dedicado ao desenvolvimento de projetos de eletrônica, de circuitos básicos a instrumentos de medição como um **osciloscópio digital baseado em microcontrolador**. Cada projeto reúne esquemático, firmware, lista de materiais e documentação, para que possa ser estudado e reproduzido.

## Objetivos

- Aplicar conceitos de eletrônica analógica e digital em projetos práticos.
- Desenvolver firmware para microcontroladores (Arduino, ESP32, STM32, Raspberry Pi Pico).
- Projetar e montar instrumentos de bancada de baixo custo, como osciloscópio, gerador de sinais e multímetro.
- Estudar aquisição e processamento de sinais: conversão A/D, amostragem, filtragem e visualização.
- Documentar cada projeto de forma clara e reproduzível.

## Projetos

| Projeto | Descrição | Plataforma | Status |
|---|---|---|---|
| [Osciloscópio digital](projetos/osciloscopio/) | Aquisição de sinais pelo ADC e exibição da forma de onda em display ou no computador | ESP32 / STM32 | 🚧 Em desenvolvimento |
| [Gerador de sinais](projetos/gerador-sinais/) | Geração de ondas senoidal, quadrada e triangular por PWM/DAC | Arduino / ESP32 | 📋 Planejado |
| [Multímetro digital](projetos/multimetro/) | Medição de tensão, corrente e resistência | Arduino | 📋 Planejado |
| [Fonte de bancada](projetos/fonte-bancada/) | Fonte ajustável com leitura de tensão e corrente | Arduino | 📋 Planejado |

> Status: ✅ Concluído · 🚧 Em desenvolvimento · 📋 Planejado

## Estrutura do repositório

```
.
├── projetos/
│   └── <nome-do-projeto>/
│       ├── firmware/        # Código-fonte do microcontrolador
│       ├── hardware/        # Esquemáticos e PCB (KiCad)
│       ├── simulacao/       # Simulações (LTspice, Falstad, Proteus)
│       ├── docs/            # Fotos, medições e relatório do projeto
│       ├── BOM.md           # Lista de materiais
│       └── README.md        # Documentação do projeto
├── referencias/             # Datasheets e materiais de estudo
└── README.md
```

## Destaque: Osciloscópio com microcontrolador

O osciloscópio é o projeto central do repositório. A proposta é construir um instrumento de baixo custo capaz de capturar e exibir sinais elétricos, explorando na prática:

- **Condicionamento de sinal**: divisor de tensão, offset e proteção da entrada do ADC.
- **Aquisição**: taxa de amostragem, resolução do ADC, uso de DMA e de buffers.
- **Disparo (trigger)**: borda de subida ou descida e nível ajustável.
- **Visualização**: em display TFT/OLED ou no computador via serial/USB.
- **Medições**: frequência, período, tensão de pico a pico e valor médio.

Detalhes, esquemático e limitações medidas estão em [`projetos/osciloscopio/`](projetos/osciloscopio/).

## Ferramentas utilizadas

| Categoria | Ferramentas |
|---|---|
| Microcontroladores | Arduino (ATmega328P), ESP32, STM32, Raspberry Pi Pico |
| Firmware | Arduino IDE, PlatformIO, STM32CubeIDE |
| Esquemático e PCB | KiCad |
| Simulação | LTspice, Falstad, Proteus |
| Visualização no PC | Python (pyserial, matplotlib) |
| Bancada | Multímetro, protoboard, fonte de bancada, ferro de solda |

## Como usar

1. Clone o repositório:
   ```bash
   git clone https://github.com/<usuario>/<repositorio>.git
   ```
2. Entre na pasta do projeto desejado em `projetos/`.
3. Siga o `README.md` do projeto: ele traz a lista de materiais, o esquema de ligação e as instruções para gravar o firmware.

## Segurança

Os projetos trabalham com **baixa tensão** (até 30 V). Não conecte as entradas dos circuitos, em especial a do osciloscópio, diretamente à rede elétrica (127/220 V) sem isolamento e proteção adequados.

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch: `git checkout -b meu-projeto`
3. Faça commit das alterações: `git commit -m "Descrição da alteração"`
4. Envie para o seu fork: `git push origin meu-projeto`
5. Abra um Pull Request.

## Autor

Projeto desenvolvido no âmbito de Iniciação Científica.

- **Aluno(a):** _nome_
- **Orientador(a):** _nome_
- **Instituição:** _instituição_

## Licença

O código está sob a licença MIT, e os arquivos de hardware (esquemáticos e PCB) sob a licença CERN-OHL-P. Consulte o arquivo `LICENSE` para mais detalhes.
