# Sistema de Gerenciamento de Estacionamento

Projeto acadêmico A3 da disciplina de **Estruturas de dados e análise de algoritmos**, desenvolvido no **6º período de Ciência da Computação**.

## Sobre o projeto

O sistema ajuda operadores de estacionamento a controlar a ocupação do pátio. Na entrada, registra a placa e aloca a primeira vaga livre. Durante a permanência, permite localizar o veículo pela placa e consultar o mapa de ocupação. Na saída, calcula o valor a pagar, libera a vaga e registra a movimentação no histórico. A interface também permite colocar vagas em manutenção e consultar os totais de ocupação.

A aplicação evoluiu de um programa de terminal para uma interface web em React e TypeScript, integrada a uma API REST em Java com Spring Boot. Os dados do pátio ficam em memória e são apagados quando a API é reiniciada ou quando a configuração é reaplicada pela interface.

## Objetivo acadêmico

A A3 propõe resolver um problema prático com estruturas de dados e algoritmos, justificar as escolhas e analisar o comportamento da solução com diferentes volumes de dados. Neste projeto, a pergunta é como organizar as vagas e os registros de modo que o sistema consiga alocar espaço, localizar veículos rapidamente e manter o mapa e o histórico coerentes após cada movimentação.

## Estruturas de dados e algoritmos

| Estrutura | Escolha e impacto |
| --- | --- |
| Matriz de vagas (`Vaga[][]`) | Representa as filas e posições do pátio. O acesso por índices custa O(1). Encontrar a primeira vaga disponível custa O(N) no pior caso, pois a entrada pode examinar todas as vagas. O relatório de ocupação também custa O(N), pois percorre o pátio para montar o mapa e os totais. |
| Tabela hash (`HashMap<String, Vaga>`) | Associa cada placa à sua vaga. A consulta tem custo médio O(1), o que permite buscar o veículo sem percorrer a matriz. A entrada adiciona essa associação e a saída a remove. |
| Lista encadeada (`LinkedList<Registro>`) | Mantém os registros por ordem de saída. A inclusão ao final custa O(1), e a consulta ao histórico percorre os registros em O(H). |

N representa o total de vagas e H representa o total de saídas registradas. Partindo de um pátio vazio, preencher N vagas sucessivamente custa O(N²), pois cada entrada inicia a procura no começo da matriz e passa pelas vagas já ocupadas.

## O que o roteiro avalia e por quê

As pontuações abaixo correspondem ao valor de cada entrega no roteiro.

| Entrega | Valor | O que é avaliado e por quê |
| --- | ---: | --- |
| 1. Definição do problema | 3 pontos | Contexto, público, objetivo e funcionalidades. Delimita o problema real que o sistema precisa resolver e orienta as decisões de implementação. |
| 2. Estruturas de dados e algoritmos | 4 pontos | Escolha e justificativa das estruturas, representação dos fluxos e análise inicial de complexidade. Mostra por que a matriz, a tabela hash e a lista atendem a operações diferentes. |
| 3. Desenvolvimento da solução | 6 pontos | Código-fonte, implementação das estruturas e algoritmos, demonstração das funcionalidades e registro das dificuldades e soluções. Permite verificar como o modelo foi aplicado ao fluxo do estacionamento. |
| 4. Testes e análise | 6 pontos | Testes com diferentes volumes, comparação do desempenho, tempos quando aplicáveis, apresentação dos resultados e análise de complexidade. Permite verificar a correção das operações e observar como o volume afeta seu custo. |
| 5. Projeto final e apresentação | 6 pontos | Relatório consolidado, código completo, apresentação dos resultados, demonstração e conclusão sobre as escolhas técnicas. Reúne as evidências de funcionamento e a interpretação dos resultados. |

## Testes desenvolvidos

- **Testes unitários com JUnit.** Verificam a alocação da primeira vaga, a recusa de placa vazia ou duplicada, a lotação, as regras de manutenção, a cobrança, a liberação da vaga e a rejeição de saídas inválidas. Esses cenários conferem se o estado do pátio permanece consistente após operações válidas e recusadas.
- **Inicialização do Spring Boot.** Verifica se o contexto da API carrega com os componentes e configurações da aplicação.
- **Testes funcionais no navegador.** Exercitam entrada, busca por placa, manutenção e liberação de vagas, saída, histórico, reutilização de vaga e reinício do pátio. A conferência do mapa, das mensagens e dos valores verifica se a interface reflete as operações realizadas na API..
- **Teste automatizado de desempenho.** Mede o cadastro de todos os veículos, 1.000 buscas por placa e 100 relatórios de ocupação em pátios de 100, 500 e 1.000 vagas. Cada cenário tem um aquecimento descartado e três repetições medidas. O teste chama diretamente o serviço Java e verifica os dados retornados. O [procedimento de desempenho](estacionamento-api/docs/testes-desempenho.md) descreve a medição e os arquivos gerados.

### Resultados de desempenho

Os valores da execução de 5 de novembro de 2026 são médias de três repetições e representam o tempo total de cada lote, em milissegundos. O relatório registra **15 testes automatizados executados, sem falhas nem erros**.

| Veículos | Todas as entradas (ms) | 1.000 buscas (ms) | 100 relatórios (ms) |
| ---: | ---: | ---: | ---: |
| 100 | 16,10 | 21,71 | 116,30 |
| 500 | 29,44 | 7,48 | 202,40 |
| 1.000 | 20,87 | 3,10 | 257,91 |

O tempo dos relatórios aumentou com o número de vagas, comportamento compatível com a varredura da matriz. Os tempos de entrada oscilaram, e as buscas ficaram mais rápidas nos cenários executados depois. Aquecimento da JVM, compilação JIT e coleta de lixo podem influenciar essas medições. A complexidade é determinada pela leitura dos algoritmos. As medições registram o comportamento do serviço em execução sequencial, fora da rede e do navegador.

## Telas do sistema

![Mapa 3D de vagas](estacionamento-api/docs/telas/02-mapa-de-vagas.png)

[Painel](estacionamento-api/docs/telas/01-painel.png) · [Entrada de veículo](estacionamento-api/docs/telas/03-entrada-de-veiculo.png) · [Saída](estacionamento-api/docs/telas/04-saida-e-cobranca.png) · [Histórico](estacionamento-api/docs/telas/05-historico.png)


## Como executar

Com o JDK 17 ou superior e o Maven, inicie a API na pasta que contém o `pom.xml`.

```powershell
cd estacionamento-api
mvn spring-boot:run
```

Em outro terminal, com Node.js 20.19+ na série 20 ou 22.13+ na série 22 e npm, inicie a interface.

```powershell
cd estacionamento-api/frontend
npm ci
npm run dev
```

Abra o endereço exibido pelo Vite, normalmente [localhost:5173](http://localhost:5173). A API roda na porta 8080, com [Swagger UI](http://localhost:8080/swagger-ui.html). Consulte também o [contrato da API](estacionamento-api/API.md) e as [requisições de exemplo](estacionamento-api/requests.http).

Na pasta do `pom.xml`, execute a suíte completa ou apenas o teste de desempenho.

```powershell
mvn test
mvn -Dtest=EstacionamentoDesempenhoTest test
```

O teste de desempenho grava as medições, as médias e os dados do ambiente em `target/resultados-testes/`.
