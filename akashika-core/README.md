# Akashika Core — destino e contrato de implantação

Destino confirmado nesta etapa: diretório `akashika-core/` no repositório guarda-chuva `armazen-nft/M-triosk-`, alternativa autorizada pelo responsável pelo PoE. Esta alteração registra a topologia e as condições de implantação. **Não contém a importação do pacote Core, um daemon outbound implementado ou uma implantação ativa.**

O repositório dedicado `armazen-nft/akashika-core` não foi localizado. Criá-lo continua sendo uma alternativa, mas nenhuma URL de repositório ou webhook deve ser descrita como existente antes de sua criação e verificação.

A distribuição Core 0.3 anteriormente entregue permanece a base de integração. Seu ZIP tem SHA-256 `37a42c1f825f6204996bbf52e5d774de2b060dba6ccaa20a200dd675b8d1a4bd`. O relato de **74 testes aprovados** pertence àquela distribuição: não comprova um daemon ou um webhook outbound novos.

## Topologia definida

| Papel | Responsabilidade | Condição de implantação |
| --- | --- | --- |
| Nó primário local | SQLite, controle de épocas, HMAC, selagem Taloh e eventual leitura de medidor | Confirmar acesso ao equipamento real; o nome proposto não é uma conexão remota |
| Restaurador independente | Código de recuperação, dicionário, cópia controlada de chaves e referência confiável da cabeça | Preparar e testar em outro equipamento ou mídia |
| Réplica externa | Receber somente cápsulas autorizadas e cifradas | Implementar e testar retenção sem propagação de exclusões; armazenamento comum não é automaticamente WORM |
| Apps Script | Consultar metadados do Blogger e publicar a cápsula confirmada pelo nó primário | Implementar e autorizar o endpoint autenticado |

Nenhuma porta de entrada do roteador ou do nó primário será aberta por este contrato. O Google permanece um espelho e uma fonte de eventos públicos; não assume a autoridade local de gravação nem passa a ser necessário para verificar uma cápsula que já esteja disponível offline.

## Fluxo necessário

1. O nó local consulta o Apps Script por HTTPS de saída para buscar eventos de publicações e revisões do Blogger.
2. O receptor local valida o envelope e registra o evento de maneira idempotente no SQLite protegido.
3. Taloh sela a época seguinte em transação, verificando o hash pai e preservando Farol e lacunas.
4. Uma fila de saída durável envia a cápsula permitida ao Apps Script por HTTPS de saída.
5. O Apps Script valida autenticação, linhagem, época e encadeamento, publica em Página dedicada e devolve um recibo autenticado.
6. Após interrupções, a fila retoma eventos sem duplicar épocas. Divergências e regressões de cabeça são recusadas explicitamente.

Enviar somente um POST ao encerrar Taloh não permite que o nó descubra sozinho uma postagem publicada no Blogger. É necessário o mecanismo de consulta de eventos. O cliente também precisa tratar o redirecionamento do Content Service para `script.googleusercontent.com` sem reenviar segredos ou corpos para destinos arbitrários.

## Incompatibilidades encontradas no bloco proposto

- O pacote Core 0.3 usa módulos planos, incluindo `akashika.py` e `blogger_bridge.py`. Ele **não** contém `akashika.daemon`; portanto, `python -m akashika.daemon` não é um ExecStart válido para essa distribuição.
- A ponte 0.3 original é um receptor HTTP local chamado pelo Apps Script. Alterar apenas `bridge.env` não converte essa ponte para outbound-only.
- O leitor de chaves atual exige **32 bytes brutos**. `openssl rand -hex 32` grava 64 caracteres hexadecimais e uma quebra de linha. Para uma chave bruta nova, a forma compatível é `openssl rand 32`, em destino privado e sem sobrescrever uma chave existente.
- No Core 0.3, a chave de vigilância fica em um arquivo separado do SQLite, com nome derivado do banco (`.guard.key`). A seleção de um diretório externo para essa chave ainda precisa ser implementada e migrada; declarar `AKASHIKA_HMAC_KEY_FILE` não altera o comportamento da classe atual.
- A chave de autenticação da ponte deve ser independente da chave de vigilância. Um token comum colocado no ambiente não substitui por si só o protocolo HMAC entre as duas pontas.
- `EXECUTION_HOST=piraquara-edge-node-01 (Cluster Local / GL.iNet Beryl AX Edge)` não é uma atribuição shell válida. O identificador deve permanecer sozinho no valor; a descrição fica em comentário ou documentação.
- Uma etiqueta de medidor e uma variável de ambiente não demonstram medição física. Energia permanece `null` até existir coleta, unidade, delimitação do ciclo e calibração verificáveis.

## Segredos e autenticação

A proteção de Git está em `.gitignore`. Ela também cobre arquivos auxiliares SQLite, `bridge.env`, cópias e diretórios de segredos. Arquivos já rastreados não são removidos do histórico por adicionar uma regra de ignore; o conjunto preparado para commit deve ser revisado antes de importar o Core.

Não aplicar `chown -R $USER /etc/akashika`. A instalação deverá usar um usuário de serviço e permissões restritas somente nos diretórios necessários. Nenhuma chave de produção foi gerada, gravada em Git ou transportada nesta alteração.

O Web App pode ser acessível publicamente para permitir o transporte a partir do nó privado, mas suas operações de escrita devem exigir autenticação na aplicação antes de executar ações como proprietário. O segredo não deve aparecer em URL, código público ou logs. O contrato deverá vincular ação, conteúdo, linhagem e um identificador de requisição; a resposta também deverá ser autenticada. HMAC não fornece assinatura pública verificável por qualquer terceiro.

## Configuração e serviço

`deployment/bridge.env.example` é um **contrato proposto**, com valores secretos ausentes. Seus nomes de variáveis não significam que os adaptadores correspondentes já existam no Core 0.3.

O serviço systemd definitivo só deve ser criado depois que seu ExecStart referenciar um arquivo ou módulo efetivamente incluído na distribuição, com o modo de operação testado. Antes de ativá-lo: executar validação do serviço, confirmar a inicialização com chaves separadas, confirmar a recusa de key/reset indevidos e testar reinício sem perda nem repetição de eventos.

Nenhum arquivo foi instalado em `/etc/systemd/system`, nenhum daemon local foi iniciado e nenhuma implantação Web App foi confirmada nesta etapa.

## Trabalho pendente para ativar

- Recuperar o ZIP Core 0.3 em um ambiente de execução disponível e conferir seu manifesto.
- Importar o código integral no destino Git escolhido, mantendo dados e chaves fora do repositório.
- Implementar o cliente local outbound, a fila durável, o endpoint Apps Script e o suporte explícito à chave de vigilância externa.
- Testar assinaturas adulteradas, replay, concorrência, paginação, recibo perdido, indisponibilidade, retorno após falha e restauração independente.
- Configurar o equipamento real e obter a URL real da implantação Web App depois de autorizado o acesso Google.
- Testar uma publicação real; só então registrar o estado como ativo.
- Implementar e testar a réplica cifrada sem propagação de exclusões, incluindo o procedimento de restauração e a referência independente da cabeça.

Referências oficiais verificadas para o transporte:

- https://developers.google.com/apps-script/guides/web
- https://developers.google.com/apps-script/guides/content
