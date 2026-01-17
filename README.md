# BOOTCAMP_SANTANDER_EXCEL_Invest
# 📈 Simulador Estratégico de Investimentos (FIIs & Renda Fixa)

![Excel](https://img.shields.io/badge/Excel-Dashboard-brightgreen)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Library-Pandas-orange)
![XlsxWriter](https://img.shields.io/badge/Library-XlsxWriter-lightgrey)

## 📝 Descrição do Desafio
Este projeto foi desenvolvido como um laboratório prático para aplicar conceitos de **Excel e Python** no mercado financeiro. O objetivo é criar uma ferramenta que automatize a simulação de investimentos em **Fundos Imobiliários (FIIs)** e **Renda Fixa**, auxiliando o investidor a visualizar o efeito dos juros compostos e a planejar sua alocação estratégica de capital.

A solução proposta vai além de uma planilha estática: o código gera um **Dashboard interativo** com cálculos dinâmicos, onde a alteração de uma variável (como o aporte mensal ou o prazo) atualiza instantaneamente todos os gráficos e projeções de patrimônio e renda passiva.

---

## 🚀 Funcionalidades
- **Interface Interativa:** Dashboard com design limpo, sem linhas de grade, focado na experiência do usuário (UX).
- **Cálculos Automáticos:** Aplicação de fórmulas financeiras nativas (`FV/VF`) para projeção de juros compostos.
- **Estratégia de Alocação:** Sugestão de divisão de aportes entre FIIs de Tijolo, FIIs de Papel e Renda Fixa (Selic).
- **Visão por Ativo:** Demonstração do patrimônio final acumulado especificamente em cada classe de ativo.
- **Projeção Anual:** Gráfico de colunas que exibe a evolução do capital ano a ano, evitando poluição visual.
- **Reinvestimento de Dividendos:** Simulação do "Efeito Bola de Neve" considerando o reinvestimento automático dos proventos.

---

## 🛠️ Tecnologias Utilizadas
- **Python 3**: Lógica de programação e automação.
- **Pandas**: Estruturação dos dados da simulação.
- **XlsxWriter**: Engine avançada para criação do arquivo Excel, responsável por:
  - Formatação de células (moeda, porcentagem, cores).
  - Inserção de fórmulas dinâmicas que permitem a edição no Excel.
  - Criação de gráficos estilizados e layout de Dashboard.

---

## 📊 Estrutura do Arquivo Gerado
Ao executar o código, o usuário recebe um arquivo `.xlsx` contendo:
1. **Painel de Controle:** Células editáveis para Investimento Inicial, Aporte Mensal, Prazo e Taxas.
2. **Cards de Métricas:** Destaque para Patrimônio Final, Renda Passiva Estimada e Lucro Total.
3. **Tabela de Aportes:** Guia prático de quanto investir mensalmente em cada categoria conforme a estratégia.
4. **Gráfico de Evolução:** Projeção visual do crescimento do patrimônio ao longo dos anos.



---

## ⚙️ Como Utilizar
1. Copie o código Python disponibilizado neste repositório.
2. Execute o script em um ambiente como o **Google Colab** ou **Jupyter Notebook**.
3. Certifique-se de ter a biblioteca `xlsxwriter` instalada (`!pip install xlsxwriter`).
4. Após o download, abra o arquivo no **Microsoft Excel**.
5. Altere os valores nas **células amarelas** e observe os gráficos e resultados mudarem automaticamente.

---

## 🎓 Objetivos de Aprendizado Alcançados
- Criação de ferramentas de simulação financeira automatizadas.
- Aplicação de cálculos de rendimento mensal e dividendos.
- Documentação técnica e estruturação de processos para portfólio.
- Uso de bibliotecas de automação para geração de relatórios profissionais.

---
**Desenvolvido por [Felipe_Ramazzini]** *Projeto parte do desafio de simulador de investimentos em FIIs.*
