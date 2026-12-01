# Desconto máximo em horários ociosos

Simulador da pesquisa da AV2 de Metodologia da Pesquisa e de Álgebra Linear e Geometria Analítica, do curso de Engenharia de Software da UniCatólica do Rio Grande do Norte.

O simulador calcula o maior desconto que uma barbearia pode dar num combo em horário de baixa ocupação sem perder lucro:

    d ≤ g / (x + g) × (P − v) / P

Na fórmula:

- **x** é a média semanal de clientes que já pagariam o preço cheio naquela faixa de horário.
- **g** é o número de clientes novos que a promoção atrai.
- **P** é o preço cheio do combo.
- **v** é o custo do produto que vem no combo.

## Como abrir

Abra o `index.html` em qualquer navegador. O simulador é uma página só e não precisa de servidor nem de instalação.

## O que tem na página

- A matriz de ocupação, com os dias de segunda a sábado e três faixas de horário: manhã, tarde e fim do dia. Uma faixa conta como ociosa quando está abaixo de 30% de ocupação.
- O desconto máximo de cada faixa ociosa, com a conferência de capacidade (x + g ≤ C) e o teto de 90%.
- A leitura inversa: quantos clientes novos um desconto escolhido precisa atrair.
- A tabela de sensibilidade, com uma aba para combo com produto (margem de 70%) e outra para combo só de serviço (Tabela 2 do artigo).

Os dados são hipotéticos e ilustram o método. A regra de cálculo é a mesma do sistema de agendamento estudado no artigo.
