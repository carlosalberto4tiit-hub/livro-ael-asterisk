# Capítulo 6: Filas e Estratégias de Distribuição de Chamadas

------------------------------------------------------------------------

## 6.1 - O que são Filas?

As filas (Queues) são uma das aplicações mais poderosas do Asterisk,
projetadas para gerenciar e distribuir um grande volume de chamadas
recebidas para um grupo de agentes. Elas são a espinha dorsal de
qualquer Call Center ou serviço de atendimento ao cliente, oferecendo
funcionalidades como música de espera, anúncios, estratégias de
roteamento e relatórios detalhados.

## 6.2 - Configurando Filas

A configuração de filas é feita principalmente no arquivo `queues.conf`,
que trabalha em conjunto com o dialplan. Nele, você define os parâmetros
da fila, como a música de espera, o tipo de distribuição e os membros
(agentes).

#### Exemplo de configuração básica em `queues.conf`:

``` ini
[suporte-tecnico]
musiconhold = default
strategy = ringall
timeout = 15
retry = 5
maxlen = 20
announce-frequency = 60
member => PJSIP/101,0,Suporte 1
member => PJSIP/102,0,Suporte 2
```

Nesta configuração:

- `musiconhold`: Define a música de espera.
- `strategy`: Define como as chamadas são distribuídas (`ringall`,
  `roundrobin`, `leastrecent`, etc.).
- `timeout`: Tempo máximo que a chamada espera na fila.
- `member`: Adiciona um agente à fila, com seu respectivo canal e uma
  descrição opcional.

## 6.3 - A Aplicação `Queue()` no AEL

No AEL, a interação com a fila é feita através da aplicação `Queue()`.
Ela conecta a chamada que chega ao contexto do dialplan com a fila
configurada em `queues.conf`.

#### Sintaxe e Opções

A sintaxe completa da aplicação `Queue()` é
`Queue(nome_da_fila, <opções>, <url>, <custom-log>, <ring-in-use>);`. As
opções (ou flags) são especialmente importantes para controlar o
comportamento da fila. As mais comuns incluem:

**t**  
Permite que o membro da fila (agente) transfira a chamada.

**T**  
Permite que o chamador (cliente) transfira a chamada.

**c**  
Permite que o dialplan continue na próxima linha de prioridade após a
fila ser atendida. Sem essa opção, a chamada encerra.

**C**  
Permite que o dialplan continue na próxima linha de prioridade se a
chamada falhar na fila (ex: timeout).

**k**  
Força a gravação da chamada na fila.

**w**  
Ativa a função de "sussurro" (whisper), que permite que o agente ouça um
áudio especial antes de ser conectado ao chamador.

#### Exemplo de uso no AEL com a flag `c`

Neste exemplo, a flag `c` é usada para que, após o atendimento, a
chamada continue para uma pesquisa de satisfação.

``` ael
context fila-com-pesquisa {
    _s => {
        Answer();
        Verbose(1, "Chamada entrando na fila de suporte.");
        // A flag 'c' garante que o dialplan continue após o agente atender
        Queue(suporte, c); 
        
        // Se a chamada foi atendida com sucesso, continua aqui
        Verbose(1, "Chamada atendida e finalizada. Desviando para a pesquisa de satisfacao.");
        // Redireciona para o contexto da pesquisa
        Goto(pesquisa-satisfacao, s, 1);
        
        Hangup();
    }
}
```

#### Variáveis e Parâmetros de Configuração Dinâmica

Você pode sobrescrever as configurações do `queues.conf` no próprio
dialplan, usando variáveis de canal. As variáveis abaixo são lidas pela
aplicação `Queue()` e alteram seu comportamento em tempo real.

- `QUEUE_MAX_WAIT_TIME`: Define o tempo máximo de espera na fila,
  sobrescrevendo o `timeout` do `queues.conf`.
- `QUEUE_MAX_RECENT_CALLS`: Define o número máximo de chamadas recentes,
  útil para estratégias como `leastrecent`.
- `QUEUE_MUSICONHOLD`: Define uma música de espera específica para esta
  chamada, substituindo a padrão.
- `QUEUE_TRANSFER_KEY`: Permite que o chamador transfira a chamada para
  um contexto diferente ao pressionar uma tecla.

**Exemplo de uso de variáveis dinâmicas:**

``` ael
context fila-dinamica {
    _s => {
        Answer();
        // Define uma música de espera customizada apenas para esta chamada
        Set(QUEUE_MUSICONHOLD=musica-de-espera-vip);
        // Define um tempo máximo de espera de 30 segundos
        Set(QUEUE_MAX_WAIT_TIME=30);
        Queue(fila-padrao);
        Hangup();
    }
}
```

## 6.4 - Estratégias de Distribuição (Strategies)

A escolha da estratégia de distribuição é crucial para o desempenho do
seu Call Center:

- **`ringall`**: Toca para todos os agentes disponíveis na fila ao mesmo
  tempo. O primeiro a atender fica com a chamada.
- **`roundrobin`**: Distribui as chamadas de forma circular entre os
  agentes.
- **`leastrecent`**: Envia a chamada para o agente que ficou mais tempo
  sem receber uma chamada.
- **`fewestcalls`**: Envia a chamada para o agente que atendeu o menor
  número de chamadas.
- **`random`**: Distribui as chamadas aleatoriamente.

## 6.5 - Pós-atendimento e `queue_log` Customizado

Um sistema de fila eficiente não termina quando a chamada é atendida ou
encerrada. É fundamental capturar o status final e, opcionalmente,
continuar o dialplan para ações como uma pesquisa de satisfação.

#### Variáveis de Retorno da Fila

Após a aplicação `Queue()`, a variável `${QUEUESTATUS}` é populada com o
resultado da tentativa de conexão, que pode ser:

- **ANSWER**: Um agente atendeu a chamada.
- **TIMEOUT**: O tempo limite de espera foi atingido.
- **FULL**: A fila estava cheia.
- **JOINEMPTY**: A chamada entrou na fila, mas não havia agentes
  disponíveis.
- **LEAVEEMPTY**: A chamada saiu da fila, pois não havia agentes
  disponíveis.
- **ABORT**: O chamador desistiu e desligou.

#### Usando `Gosub()` para Mensagens Pós-atendimento ao Agente

O Asterisk permite que você toque um áudio personalizado para o agente
no momento em que ele atende a chamada. Isso é conhecido como "whisper"
(sussurro) e é extremamente útil para fornecer contexto sobre o tipo de
chamada ou a fila de onde ela veio. A aplicação `Gosub()` é perfeita
para isso.

Para habilitar essa função, você deve adicionar a opção `w` no `Queue()`
em seu dialplan, e em seguida, configurar um contexto para ser executado
via `Gosub()`.

**Exemplo:**

``` ael
// extensions.ael
context fila-com-sussurro {
    _s => {
        Answer();
        Verbose(1, "Chamada entrando na fila de suporte.");
        // A flag 'w' aciona o contexto de sussurro antes de conectar a chamada
        Queue(suporte, w); 
        
        // Se a chamada foi atendida com sucesso, continua aqui
        if (${QUEUESTATUS} == "ANSWER") {
            Verbose(1, "Chamada atendida. Desviando para a pesquisa de satisfacao.");
            Goto(pesquisa-satisfacao, s, 1);
        } else {
            Verbose(1, "Chamada nao atendida. Status: ${QUEUESTATUS}.");
            Playback(sem-atendentes-disponiveis);
            Goto(caixa-postal-suporte, s, 1);
        }
        Hangup();
    }
}

// Este é o contexto que executa a função de sussurro
context sussurro-agente {
    _s => {
        // Toca um arquivo de áudio apenas para o agente que atendeu a chamada
        Playback(chamada-da-fila-de-suporte);
        
        // Retorna o fluxo de controle para a Queue()
        Return();
    }
}
```

No exemplo acima, a flag `w` na aplicação `Queue()` diz ao Asterisk para
executar o contexto `sussurro-agente` no canal do agente, tocar o áudio
`chamada-da-fila-de-suporte` e, em seguida, usar `Return()` para retomar
a conexão com o chamador, garantindo que o agente ouça a mensagem antes
de iniciar a conversa.

## 6.6 - Casos Especiais: `UniqueID` e `LinkedID` Ausentes

Em certas situações, especialmente quando uma chamada desliga antes de
ser completamente estabelecida, os registros no `queue_log` podem não
conter o `UniqueID` ou o `LinkedID`. Isso é importante para sistemas de
relatórios que dependem desses identificadores para rastrear a jornada
completa de uma chamada. O `UniqueID` identifica a chamada original,
enquanto o `LinkedID` identifica a chamada para o agente, vinculando os
dois.

### Soluções para Dados Ausentes

Para lidar com a ausência de identificadores, você pode implementar uma
das seguintes soluções no seu dialplan. Elas garantem que a informação
seja registrada de forma consistente.

#### Opção 1: Usando a aplicação `QueueLog()`

A aplicação `QueueLog()` é a solução mais direta para adicionar entradas
personalizadas ao arquivo `queue_log`. Ela permite que você crie um log
customizado com a informação que precisa, ancorando a informação no log
da fila e facilitando a depuração e a criação de relatórios.

**Exemplo de código AEL:**

``` ael
context log-seguro-queue {
    _s => {
        // ... Lógica da fila ...

        // Verifique se a variável LinkedID está vazia
        if (${ISNULL(${LINKEDID})}) {
            // Se estiver, atribua o UniqueID da chamada original ao LinkedID
            Set(LinkedID=${UNIQUEID});
            Verbose(1, "LinkedID estava ausente, preenchendo com UniqueID: ${LINKEDID}");

            // Use QueueLog() para criar uma nova entrada no log da fila, garantindo o registro.
            // O evento 'CORRIGIDO' serve para indicar que a correção foi aplicada.
            QueueLog(${QUEUE_NAME}, , ${UNIQUEID}, CORRIGIDO, "LinkedID preenchido");
        }
        
        // A partir daqui, você pode usar a variável ${LINKEDID} com segurança
        Verbose(1, "ID da chamada no log: ${LINKEDID}");

        // Lógica para registrar dados no banco de dados ou em outros logs.
        // ...
    }
}
```

#### Opção 2: Usando CEL (Channel Event Logging)

Para um controle ainda mais granular e um registro centralizado, o CEL é
a escolha ideal. Ele registra cada evento e mudança de estado de um
canal em um banco de dados, permitindo que você capture eventos
específicos como a ausência de um ID.

**Exemplo de código AEL:**

``` ael
context log-seguro-cel {
    _s => {
        // ... Lógica da fila ...

        // Verifique se a variável LinkedID está vazia
        if (${ISNULL(${LINKEDID})}) {
            // Registra um evento de erro específico no CEL
            // O evento 'ID_AUSENTE' é customizado para indicar o problema.
            CELGenUserEvent(ID_AUSENTE, "UniqueID=${UNIQUEID}", "LinkedID_Invalido");
        }
        
        // A partir daqui, você pode usar a variável ${LINKEDID} com segurança
        Verbose(1, "ID da chamada no log: ${LINKEDID}");

        // Lógica para registrar dados no banco de dados ou em outros logs.
        // ...
    }
}
```

Ambas as opções permitem que você garanta a integridade dos dados, mas a
escolha entre elas dependerá da sua arquitetura de logging. Para logs de
fila, o `QueueLog()` é o método mais direto. Para relatórios e análises
mais complexas que dependem de um banco de dados, o CEL pode ser a
melhor escolha.

[Voltar para o Índice](index.html)
