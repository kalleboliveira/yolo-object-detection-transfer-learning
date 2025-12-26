# 🧠 Detecção de Objetos com YOLO e Transfer Learning

![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)
![YOLO](https://img.shields.io/badge/YOLO-Darknet-red.svg)
![Colab](https://img.shields.io/badge/Google%20Colab-Ready-orange.svg)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-success.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## 📌 Sobre o Projeto

Este projeto faz parte de um desafio prático da **DIO (Digital Innovation One)**, com foco em **Detecção de Objetos utilizando a rede YOLO (You Only Look Once)**.

Foi aplicado **Transfer Learning** sobre um modelo YOLO pré-treinado, utilizando imagens **já rotuladas do dataset COCO**, com execução do treinamento e inferência no **Google Colab**.

O objetivo principal é compreender todo o fluxo de trabalho da rede YOLO, desde a preparação do ambiente até a visualização das detecções em imagens reais.

---

## 🎯 Objetivos do Desafio

✔️ Utilizar a arquitetura YOLO  
✔️ Aplicar Transfer Learning  
✔️ Trabalhar com imagens rotuladas (COCO Dataset)  
✔️ Realizar inferência em imagens reais  
✔️ Detectar pelo menos **duas classes**  
✔️ Executar o projeto no Google Colab  

---

## 🧾 Base de Dados

Foi utilizado o **COCO Dataset (Common Objects in Context)**, que contém imagens rotuladas de diversos objetos do cotidiano, como:

- Pessoas
- Bicicletas
- Animais
- Veículos
- Objetos urbanos

📎 Site oficial:  
https://cocodataset.org/#home

---

## ⚙️ Metodologia

- Utilização de modelo YOLO pré-treinado
- Transfer Learning para adaptação do modelo
- Treinamento com subconjunto reduzido de imagens
- Execução no Google Colab
- Inferência em imagens reais para validação

---

## 🖼️ Exemplo de Resultado

O modelo foi capaz de identificar corretamente múltiplos objetos em uma mesma imagem, como:

- 🐶 Dog  
- 🚲 Bicycle  
- 🚚 Truck  

Cada objeto é detectado com sua respectiva **bounding box** e classe.

---

## 🚀 Tecnologias Utilizadas

- Python
- YOLO (Darknet)
- Google Colab
- Dataset COCO
- OpenCV
- Deep Learning (CNN)

---

## 📁 Estrutura do Repositório

yolo-object-detection-transfer-learning/
│
├─ notebooks/
│ └─ yolo_transfer_learning_colab.ipynb
│
├─ images/
│ └─ exemplos_deteccao.png
│
├─ README.md
└─ LICENSE

---

## ✔️ Conclusão

Mesmo utilizando um número reduzido de imagens, foi possível:

✔️ Aplicar Transfer Learning com YOLO  
✔️ Realizar detecção de objetos com sucesso  
✔️ Validar o funcionamento da rede em imagens reais  

O projeto cumpre o objetivo didático proposto pela DIO, demonstrando domínio conceitual e prático sobre redes de detecção de objetos.

---

## 🧑‍💻 Autor

**Denis Kalleb O. Costa**  
Projeto desenvolvido no contexto do Bootcamp DIO — Machine Learning
