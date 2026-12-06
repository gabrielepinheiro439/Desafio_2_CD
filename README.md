# Desafio 2: Análise Exploratória e Teste de Hipótese em Python

## 👥 Integrantes da Equipe

- **Sara Gabriele Pinheiro Sanches**  
- **Natanael Christian Nunes Damasceno**  
- **Rebeca Bequiman Araujo**

---

## 🔗 Link do Google Drive

- **Pasta/Arquivos do Projeto**: [https\://drive.google.com/drive/folders/1b8KwGariMgq\_LDGB5ZHUzbvkoMvLOsn0?usp=drive\_link](https://drive.google.com/drive/folders/1b8KwGariMgq_LDGB5ZHUzbvkoMvLOsn0?usp=drive_link)

---

## 📌 1\. A Base Escolhida

- **Fonte dos Dados**: Modelo reanálise oceanográfico **CMEMS / GLORYS12V1** (Copernicus Marine Service) cobrindo a região polar do Oceano Austral (latitudes 80°S a 60°S e longitudes 180°W a 30°W) para o ano de 2026\.  
- **Tamanho da Base**: 540 observações (superando o requisito mínimo de 300 linhas).  
- **Por que escolhemos essa base?**: A salinidade da água do mar é uma variável biogeoquímica fundamental para entender o derretimento do gelo marinho, a formação de massas d'água profundas e o transporte de calor no planeta. Trabalhar com dados tridimensionais (espaço, tempo e profundidade) exige capacidades computacionais além do suporte tradicional de planilhas eletrônicas.

---

## ❓ 2\. As Perguntas Investigadas

1. **Pergunta 1 (Sazonalidade)**: *Como a salinidade média da camada de superfície varia ao longo dos meses de Janeiro a Setembro de 2026 no Oceano Austral?*  
2. **Pergunta 2 (Perfil Vertical)**: *Como a concentração de sal se comporta à medida que a profundidade aumenta (da superfície até \~92m)?*  
3. **Pergunta 3 (Teste de Hipótese \- Comparação de Grupos)**: *Existe diferença estatisticamente significativa entre a salinidade média mensal da superfície (0,49m) e a salinidade da camada profunda (92,33m)?*

### Por que essas perguntas importam?

Para cientistas ambientais e gestores de políticas climáticas, entender se as alterações de salinidade estão restritas à camada superficial ou se afetam águas mais profundas é essencial para modelar a dinâmica do clima global e prever o ritmo de descongelamento polar.

---

## 🛠️ 3\. Preparação dos Dados

- **Inspeção de Tipos**: Leitura e conversão das datas para formato temporal e verificação da integridade das 10 estações oceanográficas.  
- **Tratamento de Ausentes**: A base completa apresentou zero valores nulos ou duplicados.  
- **Agrupamento e Estruturação**: Agrupamento das 540 observações em matrizes mensais por camada de profundidade para permitir a análise pareada (Janeiro a Setembro, n \= 9 pares mensais).

---

## 📊 4\. Análise e Resultados Estatísticos

| Mês | Salinidade Superfície (0,49m) \[PSU\] | Salinidade Profunda (92,33m) \[PSU\] | Diferença (Superfície \- Profunda) \[PSU\] |
| :---- | :---- | :---- | :---- |
| **Janeiro** | 32,87 | 34,13 | \-1,26 |
| **Fevereiro** | 33,07 | 34,08 | \-1,01 |
| **Março** | 33,25 | 34,08 | \-0,83 |
| **Abril** | 33,41 | 34,10 | \-0,69 |
| **Maio** | 33,59 | 34,11 | \-0,52 |
| **Junho** | 33,69 | 34,09 | \-0,40 |
| **Julho** | 33,73 | 34,14 | \-0,41 |
| **Agosto** | 33,85 | 34,08 | \-0,23 |
| **Setembro** | 33,91 | 34,15 | \-0,24 |
| **Média** | **33,48 PSU** | **34,11 PSU** | **\-0,63 PSU** |

- **Superfície (0,49m)**: Média \= 33,48 PSU \| Desvio-Padrão \= 0,35 PSU. Mostra tendência constante de elevação do sal durante os meses de outono/inverno polar devido à formação de gelo marinho (rejeição de água doce).  
- **Profundidade (92,33m)**: Média \= 34,11 PSU \| Desvio-Padrão \= 0,02 PSU. Apresenta alta estabilidade térmica e química.

---

## 🧪 5\. Teste de Hipótese

Para responder à **Pergunta 3**, testou-se a comparação entre os dois grupos pareados (Superfície vs. 92,33m):

- **Hipótese Nula (${H}_{0}$)**: ${\mu }_{textsuperfície}={\mu }_{textprofunda}$ (Não há diferença entre as salinidades médias das duas profundidades).  
- **Hipótese Alternativa (${H}_{1}$)**: ${\mu }_{textsuperfície}eq{\mu }_{textprofunda}$ (Há diferença significativa entre as salinidades).

### Resultados Computados em Python:

1. **Teste de Normalidade (Shapiro-Wilk nas diferenças)**:  
   - Estatística \= `0,92577` \| **valor-p \= `0,442117`**  
   - *Interpretação*: Como $p>0,05$, as diferenças seguem distribuição normal, validando o uso do Teste t pareado.  
2. **Teste t Pareado**:  
   - Estatística $t=-5,24260$ \| **valor-p \= `0,000781`** (0,078%)  
3. **Teste de Wilcoxon (Não-Paramétrico de Checagem)**:  
   - Estatística $W=0,00000$ \| **valor-p \= `0,003906`**

### Conclusão do Teste:

Como o **valor-p ($0,000781$) é significativamente menor que $lpha=0,05$**, **REJEITA-SE A HIPÓTESE NULA (${H}_{0}$)**. Confirma-se com 99,92% de confiança que a água da superfície é significativamente menos salina (mais doce) que a água profunda a 92m na região polar analisada.

---

## 📈 6\. Principais Conclusões

1. A camada superficial sofre intensa variabilidade sazonal, aumentando sua salinidade de 32,87 PSU (verão) para 33,91 PSU (inverno).  
2. A camada de 92m funciona como um reservatório salino estável (\~34,11 PSU), protegido das oscilações atmosféricas diretas.  
3. A diferença entre as camadas é estatisticamente comprovada ($p=0,000781$), evidenciando a estratificação vertical da água do mar polar.

---

## 💡 7\. Reflexão

### O que ficou mais fácil em Python do que em uma planilha?

- **Automação e Reprodutibilidade**: Em planilhas, aplicar testes estatísticos pareados com checagem prévia de normalidade (Shapiro-Wilk) exige plug-ins manuais. No Python (`scipy.stats`), a execução é instantânea e 100% reprodutível.  
- **Escala de Dados**: Processar 540 linhas com agrupamentos tridimensionais e gráficos dinâmicos leva milissegundos com Pandas.  
- **Rigor Científico**: A manipulação direta dos dados no Python evita erros acidentais de arrastar fórmulas ou sobrescrever células originais.

### Divisão do Trabalho da Equipe

- **Sara Gabriele Pinheiro Sanches**: Limpeza da base de dados, estruturação da pasta `dados/` e script de ingestão.  
- **Natanael Christian Nunes Damasceno**: Análise exploratória, estatísticas descritivas e visualização de gráficos.  
- **Rebeca Bequiman Araujo**: Implementação dos testes de hipótese (`scipy.stats`), verificação de suposições (Shapiro-Wilk) e redação das conclusões.