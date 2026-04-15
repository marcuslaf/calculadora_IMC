# 📊 Calculadora de IMC em Java

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Nível-Iniciante-blue?style=for-the-badge"/>
</p>

---

## 🧠 Sobre o projeto

Este projeto é uma aplicação simples desenvolvida em **Java** que calcula o **Índice de Massa Corporal (IMC)** com base nos dados fornecidos pelo usuário e exibe o resultado em uma interface gráfica utilizando `JOptionPane`.

O objetivo principal é praticar conceitos fundamentais da linguagem, como entrada de dados, cálculos matemáticos, estruturas condicionais e formatação de saída.

---

## ⚙️ Funcionalidades

✔ Entrada de dados via interface gráfica (`JOptionPane`)  
✔ Cálculo automático do IMC  
✔ Classificação com base na tabela padrão  
✔ Resultado formatado com duas casas decimais  
✔ Exibição do resultado em janela pop-up  

---

## 📐 Fórmula do IMC


IMC = peso / (altura * altura)


---

## 📋 Tabela de Classificação

| IMC              | Classificação                  |
|------------------|--------------------------------|
| < 18.5           | Abaixo do peso                |
| 18.5 – 24.9      | Peso ideal                    |
| 25 – 29.9        | Sobrepeso                     |
| 30 – 34.9        | Obesidade Grau I             |
| 35 – 39.9        | Obesidade Grau II            |
| ≥ 40             | Obesidade Grau III           |

---

## 🖥️ Tecnologias utilizadas

- Java
- Swing (`JOptionPane`)
- `Locale`
- `String.format`

---

## 📁 Estrutura do projeto


programa/
└── Main.java


---

## ▶️ Como executar o projeto

### 🔹 1. Compilar

```bash
javac programa/Main.java
🔹 2. Executar
java programa.Main
💻 Exemplo de uso

Entrada:

Peso: 70
Altura: 1.75

Saída:

IMC do usuário é 22.86: Peso ideal
