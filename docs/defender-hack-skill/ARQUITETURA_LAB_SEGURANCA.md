# Laboratório de Segurança Defensiva

## 1. Visão do sistema

Aplicação local para aprender segurança de aplicações e infraestrutura por meio de cenários controlados. O sistema ensina como uma falha aparece, como pode ser identificada, que impacto teria e como corrigi-la. Cada exercício termina com uma verificação defensiva e uma explicação da correção.

O laboratório será reutilizável para diferentes projetos atuais e futuros. Ele não será acoplado a um produto, domínio, provedor de hospedagem ou banco de dados específico.

## 2. Objetivos

- Aprender conceitos de segurança em um ambiente seguro e repetível.
- Reproduzir falhas comuns com dados fictícios e alvos locais.
- Comparar comportamento vulnerável e comportamento corrigido.
- Praticar análise de logs, priorização de riscos e remediação.
- Manter um inventário genérico de sistemas autorizados e registrar verificações.
- Permitir evolução para verificações passivas e, mais tarde, testes ativos limitados a ambientes explicitamente autorizados.

## 3. Princípios de segurança

1. **Local primeiro:** a primeira versão funciona somente na máquina do usuário.
2. **Isolamento:** cenários vulneráveis executam em containers ou processos separados, sem acesso ao host, a dados reais ou à Internet.
3. **Dados fictícios:** nenhum cenário precisa de usuários, credenciais, arquivos ou dados reais.
4. **Escopo explícito:** qualquer verificação futura fora do laboratório exige um alvo cadastrado, autorização registrada e limites visíveis antes da execução.
5. **Sem ações escondidas:** o sistema mostra quais requisições e operações pretende executar e registra o que fez.
6. **Correção como resultado:** exercícios ensinam prevenção e validação da correção, não apenas exploração.
7. **Separação de ambientes:** o laboratório nunca compartilha configuração, segredos, rede, banco ou pipeline de deploy com aplicações reais.

## 4. Arquitetura lógica

```mermaid
flowchart LR
    U[Usuário] --> UI[Interface web local]
    UI --> API[API local de gerenciamento]
    API --> CAT[Catálogo de lições e políticas]
    API --> RUN[Orquestrador de cenários]
    RUN --> NET[Rede isolada do laboratório]
    NET --> V[Alvo vulnerável de treino]
    NET --> S[Alvo corrigido de treino]
    API --> NA[Avaliador de rede autorizado]
    NA --> SG[Validador de escopo e limites]
    SG --> LAN[Dispositivos da LAN própria/autorizada]
    API --> DB[(Banco local de progresso)]
    RUN --> LOG[Resultados e evidências sanitizadas]
```

### Componentes

- **Interface web:** catálogo de lições, instruções, estado do ambiente, resultados e recomendações.
- **API de gerenciamento:** cria sessões, controla cenários, guarda progresso e aplica limites de segurança.
- **Catálogo de lições:** metadados, objetivos, pré-requisitos, dicas, passos de correção e critérios de conclusão.
- **Orquestrador:** inicia, pausa, reinicia e destrói os ambientes locais de treino. Não executa comandos arbitrários enviados pela interface.
- **Alvos de treino:** aplicações pequenas e descartáveis com uma versão vulnerável e uma versão corrigida por lição.
- **Avaliador de rede:** módulo futuro para revisar a configuração do Wi-Fi próprio e inventariar dispositivos da LAN autorizada, sempre passando pelo validador de escopo.
- **Armazenamento local:** SQLite para progresso, configurações não secretas e relatórios resumidos.
- **Registro de eventos:** guarda início/fim do exercício, alvo, resultado e ações de reset; não guarda senhas nem tokens.

## 5. Tecnologias iniciais propostas

- **Frontend:** Angular, para manter a interface modular e acessível.
- **API/orquestrador:** ASP.NET Core, organizado em camadas de domínio, aplicação, infraestrutura e API.
- **Persistência local:** SQLite, sem conexão com bancos de produção.
- **Cenários:** aplicações didáticas pequenas em .NET; outros runtimes podem ser adicionados quando uma lição exigir.
- **Empacotamento:** Docker Compose local, com portas vinculadas a `127.0.0.1`, redes dedicadas e imagens identificadas por versão.
- **Execução sem Docker:** pode ser avaliada depois; não é requisito para a primeira versão.

As versões finais serão escolhidas durante a implementação. Dependências devem ser mínimas, mantidas e fixadas por versão.

## 6. Funcionalidades incluídas

### Primeira versão

- Catálogo de lições por tema e dificuldade.
- Objetivo, contexto, impacto, dicas graduais e explicação da correção em cada lição.
- Iniciar e encerrar um cenário local isolado.
- Reset completo do ambiente para dados iniciais fictícios.
- Comparação entre implementação vulnerável e corrigida.
- Evidência local do resultado, com opção de exportar relatório sem segredos.
- Registro de progresso por lição: não iniciada, em andamento, concluída.
- Inventário genérico de projetos e ativos, sem credenciais.
- Registro manual de verificações, achados, prioridade, correção, responsável e estado.
- Aviso permanente de que cenários vulneráveis são apenas para laboratório.
- Inventário manual de roteadores, pontos de acesso e dispositivos conectados, sem guardar credenciais.

### Lições candidatas

1. Controle de acesso e acesso indevido a recursos de outro usuário.
2. Validação de entrada e consultas parametrizadas.
3. Codificação de saída e prevenção de XSS.
4. Upload: tipo, tamanho, conteúdo e armazenamento seguro.
5. Autenticação, bloqueio e rate limiting com contas fictícias.
6. Gestão de sessão, expiração e revogação de tokens.
7. Cabeçalhos HTTP, HTTPS e política de conteúdo.
8. Tratamento de erros, logs e exposição acidental de dados.
9. Configuração insegura e gestão de segredos no ambiente local.
10. Revisão de dependências e priorização de atualizações.

Cada lição deve explicar limites e falsos positivos. A avaliação é baseada em reconhecer a causa, demonstrar a correção e confirmar o comportamento seguro.

### Outros temas para explorar

Estes temas podem virar lições posteriores, sempre com alvos locais, dados sintéticos ou exercícios de mesa:

- **Rede doméstica e Wi-Fi:** segmentação entre rede principal e convidados, configuração do roteador, firmware, WPS, criptografia e inventário de dispositivos próprios.
- **Dispositivos e IoT:** ciclo de atualização, senhas padrão como risco a identificar sem tentar usá-las, serviços desnecessários, backups de configuração e suporte do fabricante.
- **Linux e estações de trabalho:** atualizações, privilégios mínimos, serviços habilitados, permissões de arquivos, firewall local e revisão de logs.
- **Cloud e hospedagem:** exposição pública acidental, permissões excessivas, gestão de identidade, segredos em configuração, backups e recuperação. A primeira abordagem é revisar configurações exportadas, sem sondar provedores.
- **Dependências e cadeia de fornecimento:** inventário de pacotes, versões vulneráveis, origem de dependências, lockfiles e processo seguro de atualização.
- **Modelagem de ameaças:** identificar ativos, entradas, fronteiras de confiança, impactos e controles antes de implementar uma funcionalidade.
- **Monitoramento e resposta a incidentes:** reconhecer eventos em logs sintéticos, priorizar alertas, conter um cenário simulado e praticar recuperação de backup.
- **Privacidade:** minimização de dados, retenção, acesso e sanitização de relatórios.

### Benefícios esperados e limites

- **Aprendizado repetível:** cada pessoa pode reiniciar o mesmo cenário e comparar o resultado antes/depois da correção.
- **Baixo risco operacional:** o exercício não toca em usuários, dados nem serviços reais.
- **Transferência para outros projetos:** as lições ensinam princípios aplicáveis a diferentes stacks; cada achado real ainda precisa ser confirmado no sistema correspondente.
- **Evidência organizada:** o registro ajuda a acompanhar correções e evitar repetir verificações sem necessidade.
- **Limite de automação:** scanners podem gerar falsos positivos e deixar de detectar falhas de lógica. Resultado automático não é prova final; revisão humana e contexto continuam necessários.

### Assuntos para entender e simular sem criar capacidade ofensiva

O aprendizado conceitual será profundo o bastante para explicar como cada técnica funciona, quais condições a tornam possível e que partes do sistema são afetadas. Não ficará restrito a reconhecer nomes ou ler alertas. O limite é não transformar esse conhecimento em uma ferramenta reutilizável para atacar sistemas reais.

Cada lição deve explicar, em linguagem clara:

1. **Objetivo e modelo de ameaça:** o que um invasor tenta obter e quais ativos estão em risco.
2. **Estrutura e sequência:** os componentes envolvidos, as etapas gerais e as fronteiras de confiança atravessadas, mostradas em diagrama ou exemplo controlado.
3. **Condição da falha:** qual configuração, comportamento ou controle ausente permite o problema.
4. **Impacto e sinais:** o que pode acontecer e que evidências aparecem em logs, métricas ou comportamento do sistema.
5. **Defesa e validação:** como prevenir, detectar, conter, recuperar e confirmar que a correção funciona.
6. **Prática segura:** cenário local fictício, simulação determinística, log sintético ou exercício de mesa, sem alvo ou dado real.

Aplicações por tema:

- **DDoS/flood:** explicar esgotamento de recursos, dependências e mitigação; praticar com um modelo local de filas/limites, sem gerar tráfego de ataque.
- **Ransomware/malware:** explicar fases e impactos em alto nível, indicadores e plano de recuperação; analisar logs e praticar restauração com arquivos fictícios, sem criar malware ou cifrador.
- **Phishing e engenharia social:** explicar padrões de abordagem e fatores humanos; classificar mensagens fictícias e montar controles, sem enviar mensagens nem coletar credenciais.
- **Força bruta e roubo de sessão:** explicar tentativa repetida, reutilização de credenciais, riscos de sessão e controles; simular um contador de tentativas e revogação local, sem adivinhar senhas ou capturar sessões reais.
- **Ataques avançados a Wi-Fi:** explicar, por diagramas, os riscos de ponto de acesso falso, interceptação e desautenticação; treinar configuração e análise de eventos sintéticos, sem transmitir quadros de ataque, capturar handshakes ou quebrar senhas.
- **Exploração de vulnerabilidades:** explicar fluxo de dados, fronteira de confiança e causa raiz; exercitar uma aplicação didática isolada e corrigir o código, sem testar alvos reais.
- **Evasão e persistência:** entender por que dificultam detecção e como endurecimento e telemetria ajudam; investigar eventos simulados, sem implementar ocultação, bypass ou permanência.

Em resumo: vamos estudar a mecânica, a estrutura e a defesa de cada ameaça. O que fica fora é automatizar ações que possam ser usadas contra pessoas, redes ou sistemas reais.

### Evoluções possíveis

- Verificações passivas em aplicações de staging cadastradas pelo usuário.
- Auditoria de Wi-Fi próprio: identificar rede aberta ou configuração legada, modo de segurança, WPS e isolamento de convidados, usando leitura local e/ou dados exportados pelo administrador do roteador.
- Inventário de dispositivos da rede local própria, preferencialmente pela lista DHCP/clientes exportada do roteador ou pela tabela local de vizinhos (ARP/NDP); apresentar IP/MAC/nome quando disponível e permitir ocultar ou anonimizar identificadores.
- Conferências de segurança de roteadores e IoT a partir de fabricante, modelo, versão de firmware e avisos de segurança fornecidos pelo usuário.
- Descoberta local leve, limitada a uma interface e sub-rede privada selecionadas, somente após confirmação de autorização e com limites de volume e duração.
- Integração com ferramentas de análise estática e análise de dependências.
- Importação de resultados de scanners para triagem, sem executá-los automaticamente.
- Regras de escopo por domínio, caminho e método HTTP para uma futura função de teste ativo.
- Exportação de relatório técnico e resumo de remediação.

Essas evoluções ficam desativadas por padrão e não fazem parte do primeiro lançamento.

### Limites específicos do módulo de Wi-Fi e rede

- O alvo precisa ser uma rede própria ou com autorização explícita; o usuário seleciona o ponto de acesso/sub-rede e confirma o escopo antes de iniciar.
- Uma rede Wi-Fi aberta pode ser sinalizada como sem criptografia; o sistema não se conecta automaticamente a ela e não examina usuários ou tráfego de terceiros.
- A descoberta de dispositivos fica limitada à LAN privada selecionada; não percorre a Internet, redes vizinhas, faixas públicas ou sub-redes descobertas automaticamente.
- A primeira versão do módulo usa inventário fornecido pelo roteador ou descoberta local não intrusiva. Nenhuma tentativa de login no roteador ou nos dispositivos.
- Se futuramente houver verificação ativa de portas/serviços em dispositivos próprios, ela será opcional, de baixa taxa, limitada a uma lista pequena de alvos/serviços aprovada pelo usuário e sem exploração de vulnerabilidades.
- Resultados devem diferenciar fato observado, versão declarada e hipótese; fabricante ou sistema inferido por MAC não é prova de vulnerabilidade.

## 7. Funcionalidades explicitamente fora do escopo

O sistema não terá:

- Teste de carga, flood, negação de serviço ou geração de tráfego em volume.
- Brute force, password spraying, credential stuffing ou tentativa de adivinhar credenciais.
- Coleta, roubo ou exportação de credenciais, cookies, tokens ou dados de usuários.
- Persistência, backdoor, instalação silenciosa, malware ou execução escondida.
- Evasão de WAF, IDS/IPS, CAPTCHA, rate limit ou controles do provedor.
- Varredura ampla de portas, redes, endereços ou domínios descobertos automaticamente.
- Varredura de redes Wi-Fi abertas que pertençam a terceiros, conexão automática a elas ou enumeração de dispositivos de pessoas próximas.
- Captura de tráfego de terceiros, sniffing de credenciais, desautenticação/deauthentication, captura de handshake, quebra de senha Wi-Fi, falsificação de ponto de acesso ou ataque man-in-the-middle.
- Tentativas de login, exploração ou alteração de configuração em roteadores, câmeras, impressoras, celulares ou outros dispositivos reais.
- Exploração automática de sistemas públicos, terceiros ou ativos fora do escopo autorizado.
- Alteração ou exclusão de dados de produção, envio de spam ou ações em contas reais.
- SSRF com saída livre para a Internet, shell remoto ou execução arbitrária de comandos.
- Deploy público dos alvos vulneráveis ou exposição dos serviços de treino à rede local/Internet.

Os exercícios podem demonstrar conceitos de forma simulada ou dentro da rede isolada, sem implementar capacidades de uso geral para essas ações.

## 8. Controles de isolamento

- Interface e API de gerenciamento escutam somente em `127.0.0.1` na primeira versão.
- Containers vulneráveis não recebem portas públicas por padrão.
- Redes de cenários não têm rota de saída para a Internet nem acesso ao host.
- O módulo de rede não pode escolher interface ou destino fora do escopo confirmado; endereços públicos e interfaces externas são bloqueados por padrão.
- A coleta de inventário de LAN é local, limitada, visível e desligada até o usuário selecionar uma rede autorizada.
- Sem montagem de diretórios pessoais, sockets do Docker, dispositivos ou credenciais do host dentro dos containers.
- Cada sessão usa volumes e dados descartáveis; reset remove o estado do exercício.
- Limites de CPU, memória, processos, tamanho de upload e tempo de execução.
- Imagens de cenário são fixadas por versão e reconstruídas a partir de código revisável.
- A aplicação não importa automaticamente configurações `.env` nem lê segredos do sistema.
- Logs locais são sanitizados e podem ser apagados pelo usuário.
- Nenhuma telemetria externa, atualização automática de cenário ou chamada de IA na primeira versão.

## 9. Fluxo de uso

1. O usuário escolhe uma lição e lê o objetivo e o impacto.
2. O sistema mostra o alvo local e os limites do exercício.
3. O usuário inicia o cenário descartável.
4. O usuário segue as pistas e observa o comportamento da aplicação de treino.
5. O exercício apresenta uma correção e o usuário valida o resultado seguro.
6. O usuário encerra ou reinicia o ambiente; o sistema guarda apenas o progresso e o resultado resumido.
7. Se um achado for relevante para um projeto real, ele é anotado separadamente no inventário, sem copiar dados sensíveis.

## 10. Modelo de dados inicial

- **ProjectProfile:** nome local, descrição, responsável e notas não sensíveis.
- **Asset:** tipo, ambiente, identificador do ativo, criticidade e exposição declarada.
- **ScopeRule:** ativos incluídos/excluídos, métodos permitidos, limite de requisições e validade da autorização (para funções futuras).
- **Lesson:** identificador, tema, dificuldade, objetivo, passos, dicas e remediação.
- **LabSession:** lição, hora de início/fim, versão da imagem e estado de reset.
- **Finding:** título, severidade, evidência sanitizada, impacto, correção e estado.
- **RunRecord:** tipo de verificação, alvo, limites, duração, resumo e resultado.
- **NetworkProfile:** interface e sub-rede privada autorizadas, titular/responsável, método de inventário e data da confirmação de escopo.
- **NetworkDevice:** IP/MAC/nome declarado ou observado, categoria informada, origem do dado, versão do firmware (se fornecida) e observações de risco.
- **WifiAssessment:** SSID local (opcionalmente anonimizado), método de segurança declarado/observado, WPS, rede de convidados, resultado, limitações e recomendações.
- **AuditEvent:** ação local, horário e resultado; sem conteúdo de credenciais ou payloads sensíveis.

Nenhuma entidade armazena senhas, chaves, tokens, cookies ou cópias de banco de produção.

## 11. Requisitos não funcionais

- **Segurança:** princípio do menor privilégio, validação de entrada, dependências fixadas e separação de processos.
- **Privacidade:** dados locais por padrão; relatórios exportados não incluem segredos.
- **Repetibilidade:** a mesma lição pode ser reiniciada em estado conhecido.
- **Rastreabilidade:** versão do cenário e limites são exibidos nos resultados.
- **Acessibilidade:** interface navegável por teclado, linguagem simples e contraste adequado.
- **Portabilidade:** execução local em Windows, Linux e macOS onde Docker for suportado.
- **Resiliência:** parar o controlador encerra os cenários ou permite encerrá-los de forma explícita.

## 12. Plano de entrega

1. Aprovar este modelo e fechar o escopo do MVP.
2. Criar o esqueleto separado da aplicação, configuração local e controles de isolamento.
3. Implementar catálogo e ciclo de vida de uma lição simples.
4. Criar uma lição de acesso indevido com dados fictícios e as versões vulnerável/corrigida.
5. Criar interface de resultados, reset e registro de progresso.
6. Revisar a configuração de rede e a separação de segredos antes de adicionar outras lições.
7. Adicionar lições gradualmente; só então avaliar análise passiva de staging.
8. Em uma fase separada, implementar inventário de Wi-Fi/LAN autorizado com limites e testes de isolamento próprios.

## 13. Critérios para considerar o MVP pronto

- Funciona localmente e não abre portas para interfaces externas.
- Nenhum cenário tem acesso a dados, segredos ou serviços de produção.
- Um exercício pode ser iniciado, concluído, reiniciado e removido sem deixar dados de treino.
- Cada lição mostra o risco, a correção e uma forma de validar o comportamento seguro.
- A lista de ações excluídas e os limites do laboratório estão visíveis na interface e na documentação.
- A configuração padrão nega saída dos cenários para a Internet.
- O relatório exportado não contém credenciais nem dados reais.

## 14. Decisões pendentes para a implementação

- Nome definitivo do laboratório.
- Se Docker será requisito obrigatório do MVP.
- Ordem das primeiras três lições.
- Se a interface inicial será somente em português ou preparada para outros idiomas.
- Formato de exportação de relatórios (Markdown ou HTML).
