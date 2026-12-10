# Term-metroTUPY
Exercícios para avaliação de LOP

Versão 1.1.0 

O que mudou:
Foram adicionadas estruturas condicionais (se / senão se / senão) dentro das opções 1, 2, 3 e 4 do menu.
O programa agora classifica a temperatura (usando a equivalência em Celsius ou Kelvin) e exibe uma frase correspondente:
  - 40,0 °C ou mais (≥ 313,15 K): "Estou no deserto."
  - 30,0 °C a 39,9 °C (≥ 303,15 K): "Estou na praia."
  - 20,0 °C a 29,9 °C (≥ 293,15 K): "Tempo gostoso."
  - 10,0 °C a 19,9 °C (≥ 283,15 K): "No sul faz frio."
  - 0,0 °C a 9,9 °C (≥ 273,15 K): "Quero ver a neve."
  - Abaixo de 0,0 °C (< 273,15 K): "Vou congelar."

O que permaneceu igual:
O laço de repetição (máximo de 10 execuções), a declaração das variáveis, as fórmulas de conversão e a validação do selecionador.



Versão 1.1.1

O que mudou:

1. Declaração de variáveis movida para fora do loop 
  Antes (1.1.0): As variáveis selecionador, temperatura e conversão eram redeclaradas a cada repetição do enquanto.
  Agora (1.1.1): Todas são declaradas uma única vez antes do laço, evitando falhas de compilação e otimizando a memória.

2. Validação de números negativos no menu 
  Antes (1.1.0): A condição selecionador > 4 ignorava números negativos (como -1), reiniciando o menu sem aviso.
  Agora (1.1.1): Com selecionador > 4 ou selecionador < 0, qualquer opção fora de 0 a 4 exibe a mensagem de erro corretamente.
