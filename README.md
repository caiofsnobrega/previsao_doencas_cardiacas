# Previsão de Doenças Cardiovasculares com Inteligência Artificial

*[Click here for the English version](README-en.md)*

Este projeto foi desenvolvido durante o **Curso de Ciência de Dados** da **EBAC** (Escola Britânica de Artes Criativas e Tecnologia). O objetivo é aplicar análise de dados e aprendizado de máquina para identificar fatores de risco relacionados à saúde do coração.

---

### O Problema que este Projeto Resolve

As doenças cardiovasculares estão entre as principais causas de morte no mundo. O objetivo deste projeto é construir um sistema inteligente capaz de **analisar o histórico e os hábitos de um paciente** (como idade, peso, altura, colesterol, glicose e prática de exercícios) para **prever a probabilidade de ele desenvolver uma doença cardíaca**. 

Com isso, é possível apoiar diagnósticos médicos preventivos e ajudar pacientes a mudarem seus hábitos antes que o quadro se agrave.

---

### Como o Projeto foi Feito (Passo a Passo)

Para transformar uma planilha de 10.000 pacientes em um modelo preditivo confiável, o projeto seguiu cinco etapas principais:

* **Limpeza e Preparação dos Dados:** Correção do formato dos números (como o peso dos pacientes) e remoção de registros irreais ou com prováveis erros de digitação — por exemplo, alturas de 70 cm ou 2,50 m para adultos. Ao final do filtro, restaram **9.422 registros consistentes**.
* **Análise Exploratória (Descoberta de Padrões):** Cruzamento de informações para entender o que realmente pesa na saúde do coração. Foi possível notar, por exemplo, que pacientes com colesterol alto têm uma tendência bem maior a apresentar problemas cardíacos, enquanto o nível de glicose ou a prática isolada de exercícios não se mostraram fatores determinantes sozinhos.
* **Divisão e Equilíbrio da Base:** Os dados foram divididos entre estudo (75% para o sistema aprender) e prova final (25% para testar com pacientes inéditos). Como a base já era naturalmente equilibrada (50,27% de pacientes com problemas cardíacos e 49,73% saudáveis), não foi preciso criar dados artificiais.
* **Padronização de Escalas:** Como as informações tinham medidas muito diferentes (níveis de colesterol vão de 1 a 3, enquanto a altura passa de 190 cm), os números foram colocados na mesma escala matemática para que o sistema não desse peso exagerado apenas aos números maiores.
* **Treinamento com Regressão Logística:** Utilização de um algoritmo estatístico clássico e muito eficiente para problemas de "Sim ou Não" (tem ou não tem propensão à doença), calculando a probabilidade de risco com base nos dados históricos.

---

### Principais Descobertas nos Dados

Durante a análise das informações dos pacientes, alguns padrões se destacaram:

* **O Peso do Colesterol:** Entre os pacientes saudáveis, 83% tinham níveis normais de colesterol. Já entre os pacientes com doenças cardíacas, a presença de colesterol alto foi mais de três vezes maior (17% contra apenas 4% dos saudáveis).

---

### Resultados e Desempenho do Modelo

Ao ser colocado à prova com pacientes inéditos, o modelo demonstrou um comportamento muito consistente (sem "decorar" os dados de treino) e entregou os seguintes resultados:

* **Acurácia Geral de 63%:** O sistema acertou o diagnóstico em quase dois terços dos casos avaliados.
* **Identificação de Risco (Recall):** O modelo conseguiu identificar corretamente **59% dos pacientes que realmente tinham problemas cardíacos** e **68% dos pacientes saudáveis**. Quando apontava que um paciente tinha risco cardíaco, acertava **67% das vezes** (Precisão).
* **Capacidade de Separação (Curva ROC de 64%):** Indica que o modelo possui uma capacidade intermediária de distinguir um paciente saudável de um paciente em risco, um resultado esperado diante da complexidade médica e da ausência de exames clínicos mais profundos na base de dados.

