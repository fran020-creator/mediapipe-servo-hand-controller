# 🤖 Controle de Mão Robótica com MediaPipe

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.9.0-green.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10.11-orange.svg)
![Arduino](https://img.shields.io/badge/Arduino-Firmata-yellow.svg)

**Sistema de controle de mão robótica usando detecção de gestos com MediaPipe e Arduino**

[Funcionalidades](#-funcionalidades) • [Instalação](#-instalação) • [Como Usar](#-como-usar) • [Estrutura](#-estrutura-do-projeto)

</div>

---

## 📋 Sobre o Projeto

Este projeto implementa um sistema de controle de mão robótica que replica os movimentos dos dedos humanos em tempo real. Utilizando visão computacional (MediaPipe) para detectar gestos da mão através de uma câmera, o sistema traduz esses gestos em comandos para servomotores conectados a um Arduino, criando uma interface intuitiva de controle por gestos.

### 🎯 Objetivo

Criar uma mão robótica controlada por gestos que seja capaz de replicar movimentos naturais dos dedos humanos, permitindo aplicações em próteses, teleoperação ou sistemas de controle remoto.

---

## ✨ Funcionalidades

- ✅ **Detecção de Gestos em Tempo Real**: Usa MediaPipe para detectar e rastrear os 21 pontos de referência da mão
- ✅ **Controle de 5 Dedos Independentes**: Controla individualmente cada dedo (polegar, indicador, médio, anelar e mínimo)
- ✅ **Replicação de Movimentos**: Os dedos da mão robótica replicam os movimentos da mão detectada
- ✅ **Interface Visual**: Exibe os pontos de detecção e conexões da mão em tempo real
- ✅ **Controle via Arduino**: Comunicação com Arduino via Firmata para controle dos servomotores
- ✅ **Script de Teste**: Inclui script para testar todos os servos individualmente

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.8**: Linguagem de programação principal
- **OpenCV 4.9.0**: Processamento de imagem e captura de vídeo
- **MediaPipe 0.10.11**: Framework de detecção de gestos e pose
- **pyFirmata 1.1.0**: Comunicação com Arduino via protocolo Firmata
- **Arduino**: Microcontrolador com firmware StandardFirmata
- **Servomotores**: 5 servos SG90 (ou similares) para controlar os dedos

---

## 📦 Requisitos

### Hardware
- Arduino Uno (ou compatível)
- 5 Servomotores (SG90 recomendado)
- Câmera webcam ou IP Webcam
- Cabos e componentes de montagem da mão robótica

### Software
- Python 3.8 
- Arduino IDE
- Firmware StandardFirmata no Arduino

---

## 🚀 Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/fran020-creator/mediapipe-servo-hand-controller.git
cd robotic-hand-control
```

### 2. Crie um ambiente virtual (recomendado)

```bash
python -m venv venv38
```

### 3. Ative o ambiente virtual

**Windows:**
```bash
venv38\Scripts\activate
```

**Linux/Mac:**
```bash
source venv38/bin/activate
```

### 4. Instale as dependências

```bash
pip install -r requirements.txt
```

---

## 🔧 Configuração do Arduino

### 1. Instalar Firmware Firmata

1. Abra o Arduino IDE
2. Vá em `Arquivo > Exemplos > Firmata > StandardFirmata`
3. Selecione a porta COM do seu Arduino (ex: COM8)
4. Faça o upload do código para o Arduino

### 2. Verificar Porta Serial

Edite o arquivo `servo_braco3d.py` e altere a porta COM se necessário:

```python
board = Arduino('COM8')  # Altere para a porta do seu Arduino
```

### 3. Conectar Servomotores

Conecte os servomotores aos seguintes pinos do Arduino:

| Dedo | Pino Arduino |
|------|--------------|
| Polegar | 10 |
| Indicador | 9 |
| Médio | 8 |
| Anelar | 7 |
| Mínimo | 6 |

---

## 🎮 Como Usar

### Controle por Detecção de Gestos

Execute o script principal para controlar a mão robótica com gestos:

```bash
python main.py
```

**Como funciona:**
1. A câmera captura o vídeo da sua mão
2. O MediaPipe detecta os pontos da mão em tempo real
3. O sistema calcula a distância entre os pontos dos dedos
4. Os servos são acionados para replicar os movimentos

**Gestos:**
- **Abrir dedo**: Estique o dedo (distância entre ponta e base aumenta)
- **Fechar dedo**: Dobre o dedo (distância entre ponta e base diminui)

### Testar Servos Individualmente

Para testar todos os servos:

```bash
python testar-dedos.py
```

Este script executa uma sequência de testes movendo cada dedo individualmente.

---

## 📁 Estrutura do Projeto

```
projeto/
│
├── main.py                 # Script principal - controle por gestos
├── servo_braco3d.py        # Módulo de controle dos servos
├── testar-dedos.py         # Script de teste dos servos
├── requirements.txt        # Dependências do projeto
└── README.md              # Documentação do projeto
```

### Descrição dos Arquivos

- **`main.py`**: Script principal que captura vídeo, detecta gestos com MediaPipe e controla os servos
- **`servo_braco3d.py`**: Módulo com funções para controlar os servomotores (abrir/fechar dedos, rotacionar servo)
- **`testar-dedos.py`**: Script de teste que executa uma sequência pré-definida de movimentos
- **`requirements.txt`**: Lista de dependências Python necessárias

---

## 🔍 Detalhes Técnicos

### Detecção de Gestos

O sistema usa os seguintes pontos de referência do MediaPipe para detectar o estado de cada dedo:

- **Polegar**: Distância horizontal entre pontos 17 e 4
- **Indicador**: Diferença vertical entre pontos 5 e 8
- **Médio**: Diferença vertical entre pontos 9 e 12
- **Anelar**: Diferença vertical entre pontos 13 e 16
- **Mínimo**: Diferença vertical entre pontos 17 e 20

### Controle dos Servos

- **Abrir dedo**: Servo em 0° (posição inicial)
- **Fechar dedo**: 
  - Polegar e Indicador: 160°
  - Demais dedos: 140°

### Thresholds de Detecção

- **Polegar**: Fechado quando distância < 80 pixels
- **Outros dedos**: Fechado quando diferença vertical < 1 pixel

---

## ⚙️ Configurações Avançadas

### Ajustar Sensibilidade

Para ajustar a sensibilidade da detecção, edite os valores de threshold no `main.py`:

```python
if distPolegar < 80:  # Ajuste este valor (menor = mais sensível)
    mao.abrir_fechar(10, 0)
```

### Alterar Ângulos dos Servos

Para ajustar os ângulos de abertura/fechamento, edite a função `abrir_fechar` no `servo_braco3d.py`:

```python
def abrir_fechar(pin, on_off):
    if on_off == 1:
        rotateServo(pin, 0)      # Ângulo para abrir
    else:
        rotateServo(pin, 140)    # Ângulo para fechar (ajuste conforme necessário)
```

### Usar IP Webcam

Para usar uma câmera de celular via IP Webcam, edite o `main.py`:

```python
ip_webcam_url = "http://SEU_IP:8080/video"
cap = cv2.VideoCapture(ip_webcam_url)
```

---

## 🐛 Solução de Problemas

### Servos não se movem

- Verifique se o Arduino está conectado e a porta COM está correta
- Confirme que o firmware StandardFirmata foi carregado no Arduino
- Verifique as conexões dos servos nos pinos corretos

### Detecção de mão não funciona

- Certifique-se de que a câmera está funcionando
- Verifique a iluminação do ambiente
- Mantenha a mão dentro do campo de visão da câmera

### Erro de importação

- Ative o ambiente virtual antes de executar
- Instale todas as dependências: `pip install -r requirements.txt`
- Verifique se está usando Python 3.8 ou superior

---

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

## 👨‍💻 Autor

**Seu Nome**
- GitHub: [@fran020-creator](https://github.com/fran020-creator)


---

## 🙏 Agradecimentos

- [MediaPipe](https://mediapipe.dev/) - Framework de detecção de gestos
- [OpenCV](https://opencv.org/) - Biblioteca de visão computacional
- [Arduino](https://www.arduino.cc/) - Plataforma de prototipagem
- [pyFirmata](https://github.com/tino/pyFirmata) - Biblioteca de comunicação com Arduino

---

## 📈 Melhorias Futuras

- [ ] Adicionar controle suave de velocidade dos servos
- [ ] Implementar reconhecimento de gestos específicos (punho, paz, etc.)
- [ ] Adicionar interface gráfica (GUI)
- [ ] Suporte para múltiplas mãos
- [ ] Calibração automática de thresholds
- [ ] Gravação e reprodução de sequências de movimentos
- [ ] Controle remoto via web

---

<div align="center">

**⭐ Se este projeto foi útil para você, considere dar uma estrela! ⭐**

Feito com ❤️ e Python❤️

</div>

