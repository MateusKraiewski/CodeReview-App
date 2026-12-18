# Integração: DefenderHackSkill + CodeReview Local

## Ideia

Combinar a orientação contextual da **DefenderHackSkill** com as análises locais e repetíveis do **CodeReview Local**. O CR encontra padrões e produz dados estruturados; a Skill organiza a revisão, confere os achados no código e explica risco e correção em linguagem direta.

Esta pasta registra uma proposta. A integração ainda não está implementada.

## Responsabilidades

### CodeReview Local

- Detectar linguagens e executar as skills selecionadas pelo usuário.
- Rodar ferramentas locais como Gitleaks, Semgrep, Bandit, OSV-Scanner e regras próprias.
- Exportar os achados em formato estruturado para consumo por outras ferramentas.
- Continuar funcionando sem a Skill e sem conexão de rede durante a análise.

### DefenderHackSkill

- Entender a estrutura do repositório e orientar a revisão por área de risco.
- Escolher, entre as verificações disponíveis, quais se aplicam ao projeto.
- Receber os achados do CR, remover duplicatas e verificar cada ocorrência no contexto do código.
- Explicar cenário, impacto, evidência, confiança e correção sugerida.
- Registrar limitações e verificações que não foram executadas.

A Skill não deve transformar uma ocorrência de ferramenta em vulnerabilidade confirmada sem conferir o trecho e o fluxo de dados. O CR permanece responsável pelo resultado determinístico das ferramentas.

## Fluxo proposto

1. A pessoa seleciona a pasta do projeto e o perfil de revisão.
2. A Skill faz uma leitura estática da estrutura e das instruções locais do repositório.
3. O CR executa apenas as verificações escolhidas, com o projeto como entrada e o relatório fora da pasta analisada.
4. O CR grava os resultados estruturados, incluindo achados e estado de cada análise.
5. A Skill abre somente os arquivos e linhas citados, confirma alcance e contexto e prepara o relatório consolidado.
6. A pessoa recebe achados priorizados, evidências, recomendações e limites da revisão.

## Interface inicial

O CR já oferece CLI e exportação JSON. Um fluxo inicial pode aproveitar a interface atual, por exemplo:

```bat
python -m crlocal C:\projetos\MinhaApi --skills segredos,seguranca-sast,seguranca-python --json C:\relatorios\achados.json
```

O JSON atual é uma lista de achados (`skill`, `rule_id`, `message`, `severity`, `file`, `line`, `suggestion` e `category`). A Skill consegue usar isso para um primeiro protótipo.

Para uma integração estável, vale acrescentar uma saída versionada sem quebrar `--json`, por exemplo `--json-report`. O envelope poderia registrar:

- `schema_version` e versão do CodeReview Local;
- pasta analisada, horário e linguagens detectadas;
- skills executadas, puladas ou com erro;
- achados com caminho relativo, linha, regra, severidade e sugestão;
- limitações e avisos da execução.

Uma saída SARIF também pode ser considerada para interoperar com plataformas de análise de código. O contrato deve omitir conteúdo secreto dos arquivos e manter caminhos relativos sempre que possível.

## Perfis de uso

- **Rápido:** segredos, regras SAST compatíveis e padrões próprios; sem compilar o projeto.
- **Completo estático:** verificações locais disponíveis, inventário de dependências e qualidade.
- **Assistido pela Skill:** uma passagem de revisão contextual sobre os resultados, sem alterar arquivos.

O relatório deve separar achados de ferramenta, achados confirmados pela revisão contextual e sugestões ainda não verificadas.

## Limites de segurança

- Revisar código-fonte e configuração local; não testar sistemas publicados ou terceiros.
- Não enviar código, relatórios ou segredos para serviços externos.
- Não executar scripts do repositório analisado por padrão.
- Usar processos com argumentos separados, sem montar comandos de shell a partir de nomes de arquivo ou resultados.
- Gravar relatórios fora do repositório analisado e aplicar redação a valores que pareçam credenciais.
- Manter rede desativada por padrão; qualquer atualização de ferramentas ou bases ocorre em uma ação separada e explícita.
- **Compilação precisa ser opt-in.** A skill de C# descrita no projeto usa `dotnet build`; o MSBuild pode executar alvos e tarefas definidos pelo próprio repositório. Para código não confiável, não chamar essa etapa automaticamente. Se futuramente houver execução, ela deve ocorrer em ambiente isolado, sem segredos e com limites de recursos.
- A Skill não deve editar código automaticamente na primeira versão. Deve apresentar evidência e correção para revisão humana.

## Etapas sugeridas

### Etapa 1 — Prova de conceito local

Usar a CLI e o JSON existentes. A Skill escolhe um conjunto conservador de skills, lê os achados e gera uma explicação consolidada. Sem mudança no formato nem execução de build.

### Etapa 2 — Contrato de relatório

Adicionar uma saída JSON versionada que inclua o estado das skills, versões, caminho relativo e avisos. Preservar a saída JSON atual para compatibilidade.

### Etapa 3 — Experiência integrada

Adicionar um comando ou ponto de extensão para a Skill consumir o relatório, com perfil de análise, cancelamento e apresentação de progresso.

### Etapa 4 — CI opcional

Permitir uso em pipeline com saída estruturada e limiar de falha configurável. A CI deve continuar sem enviar o código para fora do ambiente do projeto.

## Critérios para considerar a integração pronta

- A CLI antiga continua compatível.
- A análise básica não executa código do projeto nem precisa de rede.
- Falhas e ferramentas puladas aparecem claramente no relatório.
- Achados consolidados apontam para caminho e linha reproduzíveis.
- Segredos não aparecem nos logs ou no relatório sem redação.
- A Skill explica achados com evidência e não marca falsos positivos como confirmados.
- A pessoa consegue executar o CR sem a Skill e usar a Skill sem conceder acesso a um ambiente publicado.

## Relação com a pesquisa existente

Esta proposta complementa [a pesquisa de ferramentas e skills](../pesquisa-skills.md). Ela não substitui a seleção, a avaliação de licenças ou os critérios offline definidos naquele documento.
