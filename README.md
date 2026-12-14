# Transparência no Cartão Corporativo do Governo Federal (2025)

<!--
Este é o SEU README. Substitua os textos entre colchetes [ ] pelos seus.
Os comentários como este não aparecem no GitHub, mas apague-os antes de entregar.
Dica: Ctrl+Shift+V no VS Code mostra como a página vai ficar.
-->

**Autor(a):** [Johann Bornhofen Tanan Sales] · **Turma:** 09 · **Módulo 1:** Análise de Dados com Python

## 1. O problema

<!-- Em 1 parágrafo: que problema o projeto resolve e para quem? Escreva com as suas palavras. -->
[Este projeto tem a finalidade de explorar os gastos do cartão corporativo. O objetivo é entender como ele é gasto, que tipos de empresas são beneficiadas, quais órgãos gastam dinheiro, como são distribuídos os gastos sigilosos e os não sigilosos e a ausência de dados, com a finalidade de responder sobre a transparência dos gastos, o uso do cartão e sobre como ele é usado. Deste modo, a população poderá entender como os gastos públicos são feitos de modo mais simples ]

## 2. Tecnologias e técnicas

<!-- Liste o que usou e PARA QUE serviu cada item (Python, pandas, gdown, MySQL, SQL, matplotlib, seaborn, Git). -->
| Tecnologia | Para que usei |
|---|---|
| [Python, pandas, gdown, MySQL, SQL, matplotlib, seaborn, Git] | Python: Linguagem principal usada para estruturar o fluxo do projeto no notebook/scripts, executar consultas no banco, manipular dados, gerar gráficos e salvar os arquivos de saída.

pandas: Biblioteca usada para carregar, inspecionar e tratar os dados retornados das consultas em DataFrames,filtrar rankings e calcular métricas/médias para visualização.

gdown: Utilitário usado para baixar arquivos diretamente para o ambiente de trabalho/projeto.

MySQL: Sistema de gerenciamento de banco de dados relacional usado para armazenar os dados do cartão corporativo (cartao_corporativo), views (vw_transacao_completa) e objetos da camada analítica (tabelas e views da camada Gold).

SQL: Linguagem usada para consultar, filtrar, agrupar (GROUP BY), cruzar (JOIN) e agregar os dados usando recursos da linguagem.

matplotlib: Biblioteca principal de visualização usada para montar figuras, criação de graficos e salvamento das imagens (salvar_grafico).

seaborn: Biblioteca de visualização estatística baseada no matplotlib, usada para complementar a estética e facilitar gráficos estatísticos/comparativos na análise exploratória.

Git: Sistema de controle de versão usado para registrar alterações no código, manter o histórico do projeto e organizar o versionamento dos arquivos.
] |

## 3. Arquitetura do pipeline

<!-- Explique o caminho do dado (Drive -> Raw -> Silver -> Gold) e o que acontece em cada camada. -->
[1. Google Drive (Origem)
Tudo começa nos arquivos originais, guardados na nuvem. Com o gdown, o próprio Python baixa essas bases para o ambiente de trabalho. Assim, quem rodar o projeto obtém exatamente os mesmos dados, sem precisar baixar nada na mão.

2. Camada Raw (Dados Brutos)
Quando os arquivos chegam, eles entram no MySQL do jeito que vieram, sem mexer em nenhuma regra de negócio. Nessa fase, o dado ainda pode ter texto fora do padrão, campos vazios ou formatos que atrapalham as contas. Isso não é problema: a ideia é guardar uma cópia fiel da fonte, para poder conferir ou reprocessar qualquer coisa mais adiante.

3. Camada Silver (Dados Tratados e Integrados)
Aqui acontece a faxina. Os dados são limpos, ganham os tipos certos (data vira data, valor em dinheiro vira número) e são padronizados, como na identificação clara do que é transação sigilosa ou não. Depois, as informações são cruzadas e reunidas em visões integradas, como a vw_transacao_completa. O resultado é uma base confiável para responder às perguntas exploratórias.

4. Camada Gold (Dados Agregados para Negócio)
Na reta final, os dados já limpos são resumidos conforme as perguntas que queremos responder: gasto total, número de transações e ticket médio, por mês e por órgão superior. Nessa camada criamos duas versões: uma tabela fixa, que funciona como uma "foto" daquele momento, e uma VIEW, uma consulta salva que se atualiza sozinha sempre que a base muda. Com isso, os indicadores ficam prontos para alimentar os gráficos e tornar a leitura dos gastos públicos mais simples.]

## 4. Diagrama Entidade-Relacionamento (DER)

![DER da camada Silver](docs/der.png)

<!-- Explique, com as suas palavras: as 4 tabelas, as chaves (PK e FK), cada relacionamento 1:N
     e por que órgão x favorecido é uma relação N:N. -->
[O banco de dados foi organizado em quatro tabelas ligadas por chaves. No centro está a tabela de Transações, que registra cada compra individual (valor, data e status de sigilo) e usa o id_transacao como chave primária (PK). Ao redor dela ficam três tabelas de cadastro: Órgãos, Favorecidos e uma quarta dimensão complementar (como Tempo/Extrato ou Portador/Cartão). Cada uma tem a própria PK, que identifica de forma única o órgão, a empresa que recebeu o pagamento e o período ou cartão utilizado. Na tabela de Transações ficam as chaves estrangeiras (FKs), que funcionam como etiquetas apontando para essas três tabelas e ligando todas as informações de cada compra.

Os relacionamentos entre elas são de um para muitos (1:N): um mesmo cadastro pode aparecer em dezenas de compras, mas cada compra pertence a apenas um cadastro por vez. Ou seja, um órgão faz várias transações, mas cada transação sai de um único órgão. Um favorecido recebe vários pagamentos ao longo do tempo, mas cada pagamento vai para um só favorecido. E uma mesma data ou cartão reúne vários gastos, mas cada gasto acontece em uma data ou cartão específico. Por isso a chave estrangeira sempre fica do lado "muitos" (na tabela de Transações), apontando para a chave primária do lado "um".

Já entre Órgão e Favorecido a relação é de muitos para muitos (N:N), porque o vínculo vale nos dois sentidos: um órgão compra de vários fornecedores ao mesmo tempo, como hotéis, restaurantes e papelarias, e uma empresa pode receber pagamentos de vários órgãos públicos diferentes. Como um banco relacional não consegue ligar duas tabelas "muitos para muitos" diretamente sem perder o detalhe de cada operação, a tabela de Transações faz o papel de ponte. É ela que registra exatamente qual órgão pagou qual favorecido, quando o gasto aconteceu e quanto custou.]

## 5. Como executar

<!-- Passos numerados, com os comandos em blocos de código. Teste seguindo o seu próprio texto. -->
1. [...]

## 6. Principais insights

<!-- Escolha os achados mais importantes (pelo menos 5), SEMPRE com números.
     Mostre pelo menos 3 gráficos, assim:
     ![Descrição do gráfico](graficos/nome_do_arquivo.png) -->

### [Título do achado 1]

[...]

## 7. Transparência: o que dá e o que não dá para fiscalizar

<!-- 1 parágrafo com o seu parecer, apoiado em dados (investigação I5). -->
[...]

## 8. Limitações e melhorias futuras

<!-- O que a base não permite saber? O que você faria com mais tempo? -->
- [...]
