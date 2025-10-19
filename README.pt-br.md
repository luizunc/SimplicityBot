# 🎮 Simplicity - Bot para Clash of Clans

[![Versão](https://img.shields.io/badge/vers%C3%A3o-17.477.9-blue.svg)](https://github.com/luizunc/SimplicityBot)
[![Python](https://img.shields.io/badge/python-3.12-green.svg)](https://www.python.org/)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-orange.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-ativo-success.svg)](https://github.com/luizunc/SimplicityBot)

> **⚡ Funcionando atualmente na versão 17.477.9**

Um bot de automação avançado para Clash of Clans com estratégias de ataque inteligentes, coleta de recursos e gerenciamento de múltiplas contas.

[🇺🇸 English Version](README.md)

---

## ✨ Recursos

### 🎯 Estratégias de Ataque
- **Ataque de Dragão** - Estratégia poderosa baseada em dragões
- **Ataque de Dragão Elétrico** - Implantação avançada de dragões elétricos
- **Implantação Inteligente de Tropas** - Posicionamento de tropas com IA
- **Gerenciamento de Heróis** - Ativação automática de habilidades dos heróis
- **Lançamento de Feitiços** - Uso inteligente de feitiços de fúria e congelamento

### 🏆 Automação
- ⚡ **Farm Automático** - Coleta automática de recursos (Ouro, Elixir, Elixir Negro)
- 🎮 **Suporte Multi-Conta** - Gerencie até 5 contas simultaneamente
- 📊 **Rastreamento de Estatísticas** - Estatísticas de ataque e ganhos de recursos em tempo real
- 🎪 **Jogos de Clã** - Participação automática em jogos de clã
- 🏰 **Capital do Clã** - Automação de ataques na capital do clã
- 💎 **Gerenciamento de Coletores** - Esvaziamento inteligente de coletores de recursos

### 🛠️ Recursos Técnicos
- 🖼️ **Visão Computacional** - Correspondência avançada de templates usando OpenCV
- 🤖 **Integração ADB** - Suporte completo ao Android Debug Bridge
- 📱 **Suporte a Emuladores** - Compatível com MEmu, BlueStacks, LDPlayer
- 🔄 **Reconexão Inteligente** - Recuperação automática de conexão
- 🎨 **Interface Moderna** - Construída com PyQt5

---

## 📋 Requisitos

- **Python 3.12+**
- **Emulador Android** (MEmu, BlueStacks ou LDPlayer)
- **ADB (Android Debug Bridge)**
- **Windows OS**

### Dependências
```
opencv-python (cv2)
numpy
PyQt5
torch
torchvision
easyocr
adbutils
scikit-learn
scikit-image
```

---

## 🚀 Início Rápido

### 1. Instalação

```bash
# Clone o repositório
git clone https://github.com/luizunc/SimplicityBot.git
cd simplicity

# Instale as dependências
pip install -r requirements.txt
```

### 2. Configure Seu Emulador

1. Instale um emulador Android (MEmu recomendado)
2. Ative a depuração ADB nas configurações do emulador
3. Configure a resolução do emulador para **1600x900**
4. Instale o Clash of Clans no emulador

### 3. Execute o Simplicity

```bash
# Execute o executável
Simplicity.exe
```

Ou execute a partir do código-fonte:
```bash
python main.py
```

### 4. Configure

1. **Conectar Dispositivo** - Selecione seu emulador da lista de dispositivos
2. **Carregar Conta** - Adicione suas credenciais de conta
3. **Escolher Estratégia de Ataque** - Selecione ataque de Dragão ou Dragão Elétrico
4. **Definir Critérios** - Configure filtros de ataque (ouro, elixir, troféus)
5. **Iniciar Bot** - Clique em iniciar e deixe o Simplicity fazer o trabalho!

---

## 📖 Uso

### Configuração de Ataque

O bot suporta duas estratégias principais de ataque:

#### 🐉 Ataque de Dragão
- Implanta 14 dragões em padrão estratégico
- Inclui tropas de suporte de balões
- Implantação de máquina de cerco
- Todos os heróis com ativação de habilidade
- Tempo de feitiços de fúria e congelamento

#### ⚡ Ataque de Dragão Elétrico
- Implanta 10 dragões elétricos
- Otimizado para dano de raio em cadeia
- Mesmo suporte de heróis e feitiços do ataque de dragão

### Gerenciamento de Perfil

Gerencie múltiplas contas com estatísticas individuais:
- Ouro coletado
- Elixir coletado
- Elixir Negro coletado
- Total de ataques
- Distribuição de estrelas (0★, 1★, 2★, 3★)

---

## 🎯 Padrões de Ataque

O bot usa implantação sofisticada baseada em coordenadas:

- **Ataque Lado Esquerdo** - Ataca do canto superior esquerdo
- **Ataque Lado Direito** - Ataca do canto superior direito
- **Seleção Aleatória** - Escolhe aleatoriamente o lado do ataque em cada ataque

### Ordem de Implantação de Tropas
1. Dragões / Dragões Elétricos
2. Tropas de evento (se disponível)
3. Balões
4. Máquina de Cerco
5. Heróis (Rainha, Rei, Guardião, Príncipe, Campeão Real)
6. Feitiços de Fúria
7. Feitiços de Congelamento

---

## 📊 Estatísticas

Acompanhe seu progresso de farm com estatísticas detalhadas:

```json
{
  "gold": 1500000,
  "elixir": 1200000,
  "de": 15000,
  "attacks": 150,
  "stars": {
    "0": 10,
    "1": 30,
    "2": 60,
    "3": 50
  }
}
```

---

## 🔧 Configuração Avançada

### Padrões de Ataque Personalizados

Edite `attacks/attacks.py` para personalizar coordenadas de implantação:

```python
DRAGON_L = [
    (170,384), (214,348), (246,327), ...
]
```

### Correspondência de Templates

Adicione templates personalizados na pasta `Templates/`:
- Formato PNG
- Escala de cinza recomendada
- Limite de correspondência: 0.52

---

## 🛡️ Recursos de Segurança

- **Monitoramento de Conexão** - Detecta e lida com perdas de conexão
- **Recuperação de Erros** - Recuperação automática de erros do jogo
- **Proteção de Conta** - Gerenciamento seguro de credenciais
- **Atrasos Inteligentes** - Tempo semelhante ao humano entre ações

---

## 📸 Capturas de Tela

O bot inclui reconhecimento visual para:
- Abas de tropas (dragões, balões, heróis)
- Abas de feitiços (fúria, congelamento)
- Estados do jogo (carregamento, batalha, início)
- Coletores de recursos
- Recursos de clã

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para enviar um Pull Request.

1. Faça um fork do projeto
2. Crie sua branch de recurso (`git checkout -b feature/RecursoIncrivel`)
3. Faça commit de suas alterações (`git commit -m 'Adicionar algum RecursoIncrivel'`)
4. Faça push para a branch (`git push origin feature/RecursoIncrivel`)
5. Abra um Pull Request

---

## ⚠️ Aviso Legal

Este bot é apenas para fins educacionais. Use por sua conta e risco. Os desenvolvedores não são responsáveis por banimentos ou penalidades da Supercell. O uso de bots viola os Termos de Serviço do Clash of Clans.

---

## 🌟 Apoio

Se você achar este projeto útil, por favor dê uma ⭐ estrela!

### Problemas e Suporte
- 🐛 [Reportar um Bug](https://github.com/luizunc/SimplicityBot/issues)
- 💡 [Solicitar um Recurso](https://github.com/luizunc/SimplicityBot/issues)
- 💬 [Discussões](https://github.com/luizunc/SimplicityBot/discussions)

---

## 🏷️ Tags

`#clashofclans` `#coc` `#bot` `#automacao` `#python` `#opencv` `#jogos` `#farmbot` `#clash` `#supercell` `#android` `#adb` `#ia` `#visaocomputacional` `#gamebot` `#mobilebot` `#emulador` `#pytorch` `#aprendizadodemaquina` `#cocbot` `#clashbot` `#autofarm` `#automacao-jogos` `#python-bot` `#opencv-python` `#pyqt5` `#aplicacao-gui` `#multi-conta` `#farm-recursos` `#estrategia-ataque`

