# Anexo C: Referência Rápida de Aplicações e Variáveis

------------------------------------------------------------------------

Esta tabela serve como um guia de referência rápido e completo para os
comandos, aplicações e funções mais comuns do AEL, permitindo que você
encontre rapidamente a sintaxe e a descrição de que precisa.

| Comando/Função | Categoria | Descrição | Sintaxe no AEL |
|----|----|----|----|
| **`Answer()`** | Aplicação | Atende a chamada. | `Answer();` |
| **`Background()`** | Aplicação | Toca um arquivo de áudio enquanto espera uma entrada do usuário. | `Background(arquivo, opcoes);` |
| **`Playback()`** | Aplicação | Toca um arquivo de áudio e não aceita entradas. | `Playback(arquivo);` |
| **`Dial()`** | Aplicação | Inicia uma chamada para um ramal/número. | `Dial(tecnologia/destino, timeout);` |
| **`Read()`** | Aplicação | Lê dígitos do teclado do usuário. | `Read(variavel, audio, max_digitos);` |
| **`Set()`** | Aplicação | Define o valor de uma variável. | `Set(VAR=valor);` |
| **`Verbose()`** | Aplicação | Escreve mensagens no console do Asterisk. | `Verbose(nivel, "mensagem");` |
| **`Queue()`** | Aplicação | Coloca uma chamada em uma fila. | `Queue(nome_da_fila);` |
| **`QueueLog()`** | Aplicação | Adiciona uma entrada personalizada ao arquivo `queue_log`. | `QueueLog(fila, agente, uniqueid, evento, dados);` |
| **`GoSub()`** | Aplicação | Transfere o controle para uma sub-rotina com retorno. | `GoSub(contexto, extensao, prioridade);` |
| **`Voicemail()`** | Aplicação | Envia a chamada para a caixa postal. | `Voicemail(contexto, ramal);` |
| **`EXTEN`** | Variável | Número ou padrão da extensão discada. | `${EXTEN}` |
| **`CALLERID(num)`** | Variável | Número de identificação do chamador. | `${CALLERID(num)}` |
| **`DIALSTATUS`** | Variável | Status da última aplicação Dial. | `${DIALSTATUS}` |
| **`STRFTIME()`** | Função | Formata data e hora. | `${STRFTIME(${EPOCH},,%Y-%m-%d)}` |
| **`LEN()`** | Função | Retorna o comprimento de uma string. | `${LEN(${VAR})}` |
| **`MATH()`** | Função | Realiza operações matemáticas. | `${MATH(10 + 5)}` |
| **`CUT()`** | Função | Extrai uma parte de uma string baseada em um delimitador. | `${CUT(string, delimitador, campo)};` |
| **`ODBC_SQL()`** | Função | Executa uma consulta SQL via ODBC. | `${ODBC_SQL(datasource, query)}` |
| **`IF()`** | Função | Condicional embutida. | `${IF($["${VAR}" == "valor"]?true:false)}` |
| **`GLOBAL()`** | Função | Acessa variáveis globais. | `${GLOBAL(VAR)}` |
| **`BLACKLIST()`** | Função | Verifica se o `Caller ID` está na lista negra. | `${BLACKLIST()}` |
| **`CURL()`** | Função | Faz uma requisição HTTP. | `${CURL(URL)};` |
| **`JSON_DECODE()`** | Função | Extrai valores de uma string JSON. | `${JSON_DECODE(json_string, chave)};` |
| **`UPPER()`** | Função | Converte uma string para letras maiúsculas. | `${UPPER(string)};` |
| **`Pickup()`** | Aplicação | Atende uma chamada que está tocando em outro ramal ou grupo. | `Pickup(canal);` |
| **`PICKUP_CHANNEL`** | Variável | Define o canal a ser atendido pela aplicação `Pickup()`. | `Set(PICKUP_CHANNEL=PJSIP/100);` |
| **`GotoIfTime()`** | Aplicação | Vai para um ponto do dialplan com base no tempo. | `GotoIfTime(8:00-18:00|mon-fri|*|*?context,exten,pri);` |
| **`CHANNEL(hangup_handler)`** | Função | Executa um contexto específico quando a chamada é finalizada. | `Set(CHANNEL(hangup_handler)=context,exten,pri);` |
| **`CELGenUserEvent()`** | Aplicação | Gera um evento customizado para o log CEL. | `CELGenUserEvent(evento, dados);` |

[Voltar para o Índice](index.html)
