# AVA-2: Sistemas Evolutivos e Aplicados a Robótica H10322

## Descrição do Projeto
Este projeto implementa um sistema de análise facial utilizando a biblioteca **DeepFace**, capaz de realizar reconhecimento e análise de características faciais incluindo idade, gênero, etnia e emoções.

---

## 📋 Explicação do Código

### 1. **Instalação de Dependências**
```python
!pip install deepface
from deepface import DeepFace
from google.colab import files
```
- **DeepFace**: Biblioteca de deep learning para análise facial
- **google.colab.files**: Módulo para upload de arquivos no Google Colab

### 2. **Upload da Imagem**
```python
# Upload da imagem
uploaded = files.upload()

# Obtém o nome da imagem
img_path = list(uploaded.keys())[0]
```
- Permite ao usuário fazer upload de uma imagem
- Extrai o caminho do arquivo da imagem enviada

### 3. **Análise Facial**
```python
resultado = DeepFace.analyze(
    img_path=img_path,
    actions=['age', 'gender', 'race', 'emotion'],
    enforce_detection=True
)
```
**Parâmetros da análise:**
- `img_path`: Caminho do arquivo de imagem
- `actions`: Lista de análises a serem realizadas:
  - `age`: Estima a idade
  - `gender`: Detecta o gênero
  - `race`: Identifica a etnia
  - `emotion`: Reconhece emoções
- `enforce_detection`: Força a detecção de um rosto válido

### 4. **Tratamento de Resultado**
```python
if isinstance(resultado, list):
    resultado = resultado[0]
```
- DeepFace pode retornar uma lista se vários rostos forem detectados
- Este código extrai apenas o primeiro rosto detectado

### 5. **Exibição de Resultados**

#### Valores Principais
```python
print(f"\nIdade estimada: {resultado['age']} anos")
print(f"\nGênero predominante: {resultado['dominant_gender']}")
print(f"\nEtnia predominante: {resultado['dominant_race']}")
print(f"\nEmoção predominante: {resultado['dominant_emotion']}")
```
Exibe as análises mais prováveis para cada categoria

#### Probabilidades das Emoções
```python
for emocao, valor in resultado['emotion'].items():
    print(f"{emocao}: {valor:.2f}%")
```
- Mostra todas as emoções detectadas com suas respectivas probabilidades
- Emoções possíveis: `angry`, `disgust`, `fear`, `happy`, `neutral`, `sad`, `surprise`

#### Probabilidades das Etnias
```python
for etnia, valor in resultado['race'].items():
    print(f"{etnia}: {valor:.2f}%")
```
- Lista as etnias identificadas com percentuais de confiança

#### Probabilidades dos Gêneros
```python
for genero, valor in resultado['gender'].items():
    print(f"{genero}: {valor:.2f}%")
```
- Exibe os gêneros detectados com seus respectivos percentuais

---

## 🎯 Fluxo de Execução

1. **Instalar DeepFace** - Prepara o ambiente com a biblioteca necessária
2. **Importar módulos** - Carrega DeepFace e ferramentas do Colab
3. **Upload da imagem** - Usuário envia a imagem para análise
4. **Análise facial** - DeepFace processa a imagem
5. **Processamento** - Código trata múltiplos rostos (se houver)
6. **Exibição** - Resultado formatado é mostrado ao usuário

---

## 📊 Saídas do Programa

O programa retorna uma análise completa contendo:
- ✅ **Idade**: Valor numérico estimado
- ✅ **Gênero**: Classificação e percentual
- ✅ **Etnia**: Classificação étnica com probabilidades
- ✅ **Emoção**: Emoção predominante e distribuição de todas as emoções detectadas

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **DeepFace**: Library para análise facial com deep learning
- **Google Colab**: Ambiente de execução

---

## 📝 Notas Importantes

- O código foi desenvolvido para **Google Colab** (utiliza `google.colab.files`)
- Requer conexão com internet para download do DeepFace
- A qualidade da análise depende da qualidade e clareza da imagem
- Faces muito pequenas ou obscurecidas podem não ser detectadas

---

**Desenvolvido para a disciplina: Sistemas Evolutivos e Aplicados a Robótica**
