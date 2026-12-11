**POLUIÇÃO SONORA NA SALA DE AULA**

`Ema Perez | 2024264`
`Tânia Nunes | 2024324`

**Conceito / Motivação**
O ruído prejudica a aprendizagem e a saúde, mas não se vê. Criámos um objeto que mostra o barulho da sala com luz e cor, para sensibilizar e recolher dados. Os avisos do ecrã (Normal, Atenção, Muito barulho) baseiam-se em estudos de saúde.

**Referências**
OMS, ruído: menos de 35 dB nas salas.
OMS, audição segura: 85 dB, limiar do vermelho.
Shield e Dockrell (2008): ruído e desempenho escolar.

**Inputs / Outputs**
Grove Loudness Sensor (A0): mede a intensidade do som.
Fita de 8 LEDs (D6): verde, amarelo, vermelho; caixa impressa em 3D.
Porta série (9600 baud): Arduino → computador, linhas D,leitura,nível,LEDs. Sketch p5.js · GitHub Pages.

**MCU + Algoritmo**
O Arduino calibra 2 s em silêncio, converte o som em LEDs acesos e envia o nível. Calibração: silêncio [valor], barulho [valor]; limiar = pico do silêncio + 60.

**Referências técnicas**
Wiki Seeed: ligação do sensor.
Adafruit NeoPixel: controlar os LEDs.
Web Serial API: ligar a página ao Arduino.

**Registo do protótipo**
Protótipo · Vídeo (60 s). O som detetado é uma gravação de aula feita por nós na sala.

**Processo**
O sensor só deteta som próximo e os LEDs perturbavam a leitura. Passámos de 30 para 8 LEDs. (com)FORMA: [articulação].

**Uso de IA**
Claude (Anthropic): código, erros, valores de saúde e ajustes.

**LINKS**
Drive: https://drive.google.com/drive/folders/1ikfZ4hhb_iQcy61sS2elIzuJ5X-PorhH?usp=sharing
