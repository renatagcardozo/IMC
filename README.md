# Calculadora de IMC (Java)

Aplicação de console desenvolvida em **Java** para calcular o **Índice de Massa Corporal (IMC)** a partir do peso e da altura informados pelo usuário, exibindo o valor calculado e a respectiva faixa de classificação.

## 📐 Fórmula Utilizada

$$\text{IMC} = \frac{\text{peso}}{\text{altura}^2}$$

## 📊 Faixas de Classificação

| IMC | Classificação |
| :--- | :--- |
| Abaixo de `18,5` | Abaixo do peso |
| Entre `18,5` e `24,9` | Peso normal |
| Entre `25,0` e `29,9` | Sobrepeso |
| Entre `30,0` e `34,9` | Obesidade grau I |
| Entre `35,0` e `39,9` | Obesidade grau II |
| `40,0` ou mais | Obesidade grau III |

## 🛠️ Tecnologias e Recursos Utilizados

* **Java** (JDK 10+, devido ao uso de inferência de tipo com `var`)
* **`java.util.Scanner`** para leitura de entrada via teclado
* **Estruturas condicionais (`if / else if / else`)** para classificação do resultado

## ▶️ Como Executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/renatagcardozo/NOME-DO-REPOSITORIO.git](https://github.com/renatagcardozo/NOME-DO-REPOSITORIO.git)
