# Capítulo 2: Variáveis e Informações de Chamada

------------------------------------------------------------------------

## 2.1 - O que são Variáveis no AEL?

Variáveis são contêineres que armazenam informações temporárias durante
a execução do dialplan. Elas são essenciais para tomar decisões,
armazenar dados de entrada do usuário ou recuperar informações sobre a
chamada. No AEL, as variáveis são referenciadas usando a sintaxe
`${nome_da_variavel}`.

## 2.2 - Tipos de Variáveis

O Asterisk e o AEL trabalham com três tipos principais de variáveis:

- **Variáveis de Canal (Channel Variables)**: São temporárias e existem
  apenas durante a vida de uma chamada (canal). São as mais comuns e
  utilizadas.
- **Variáveis Globais (Global Variables)**: Persistem entre diferentes
  canais e podem ser acessadas por qualquer chamada no sistema. São
  úteis para configurações que precisam ser compartilhadas, como a hora
  de abertura de um escritório.
- **Variáveis de Ambiente (Environment Variables)**: Herdam valores do
  ambiente do sistema operacional, mas são menos usadas diretamente no
  dialplan.

## 2.3 - Variáveis Especiais do Asterisk

O Asterisk define diversas variáveis internas que fornecem informações
cruciais sobre o estado da chamada e o contexto do dialplan. Abaixo
estão algumas das mais importantes:

| Variável | Descrição | Exemplo de Uso |
|----|----|----|
| **`EXTEN`** | O número da extensão que o usuário discou. | `Dial(PJSIP/${EXTEN});` |
| **`CONTEXT`** | O nome do contexto atual. | `Verbose(1, "Contexto atual: ${CONTEXT}");` |
| **`CALLERID(num)`** | O número do Caller ID do chamador. | `Verbose(1, "Chamador: ${CALLERID(num)}");` |
| **`CALLERID(name)`** | O nome do Caller ID do chamador. | `Verbose(1, "Nome do chamador: ${CALLERID(name)}");` |
| **`DIALSTATUS`** | O status da última aplicação `Dial()` (ex: ANSWER, NOANSWER, BUSY). | `if (${DIALSTATUS} == "ANSWER") { ... }` |
| **`HANGUPCAUSE`** | O código de causa do desligamento da chamada. | `Verbose(1, "Causa do desligamento: ${HANGUPCAUSE}");` |
| **`CONNECTEDLINE_DIALED_NUMBER`** | O número que o usuário discou para se conectar. | `Dial(PJSIP/${CONNECTEDLINE_DIALED_NUMBER});` |

Exemplo de uso de variáveis especiais:

``` ael
context variaveis-especiais {
    _X. => {
        Answer();
        
        Verbose(1, "Chamada recebida do CallerID ${CALLERID(num)} (${CALLERID(name)})");
        
        // Disca para a extensão, com timeout de 30 segundos
        Dial(PJSIP/${EXTEN}, 30, Tt);
        
        // Checa se a chamada foi atendida ou se o ramal estava ocupado
        switch(${DIALSTATUS}) {
            case 'ANSWER':
                Verbose(1, "Chamada para ${EXTEN} foi atendida.");
                break;
            case 'BUSY':
                Playback(ramal-ocupado);
                break;
            case 'NOANSWER':
                Playback(ramal-nao-responde);
                break;
            default:
                Playback(erro-na-chamada);
                break;
        }
        
        Hangup();
    }
}
```

## 2.4 - Diferenciando Variáveis: Case-Sensitivity

É importante notar que as variáveis no AEL são **case-sensitive**, ou
seja, diferenciam letras maiúsculas de minúsculas. Por convenção, as
variáveis especiais do sistema Asterisk são escritas em letras
maiúsculas (ex: `${EXTEN}`, `${DIALSTATUS}`). Ao criar suas próprias
variáveis, você pode seguir a mesma prática para manter a consistência.

Por exemplo, `${MINHAVARIAVEL}` é diferente de `${minhavariavel}`. É uma
boa prática adotar um padrão, como o uso de letras maiúsculas e
sublinhados, para todas as variáveis personalizadas, a fim de evitar
confusão. O uso de `camelCase`, embora possível, não é a convenção
padrão na comunidade Asterisk e pode dificultar a leitura do código por
outros desenvolvedores.

### Exemplo de Variáveis Case-Sensitive

``` ael
context variaveis-case-sensitive {
    _s => {
        // As variáveis abaixo são distintas
        Set(minha_variavel=10);
        Set(MINHA_VARIAVEL=20);
        
        // Esta é uma variável de canal
        Set(CANAL_ID=${CHANNEL(id)});

        Verbose(1, "Valor 1: ${minha_variavel}");
        Verbose(1, "Valor 2: ${MINHA_VARIAVEL}");
        Verbose(1, "ID do Canal: ${CANAL_ID}");
        
        // Este comando irá retornar um erro ou um valor nulo, pois a variável 'MinhaVariavel' não foi definida
        Verbose(1, "Valor incorreto: ${MinhaVariavel}");
        
        Hangup();
    }
}
```

## 2.5 - Boas Práticas: Padronizando o Case das Variáveis

Em projetos que envolvem integrações com sistemas externos, como uma
requisição `curl` para uma API REST que retorna dados em formato JSON, é
comum que as chaves e valores das variáveis sejam recebidos em letras
minúsculas. Para garantir a consistência com as variáveis internas do
Asterisk (que utilizam letras maiúsculas), a melhor prática é converter
o valor recebido para maiúsculas antes de usá-lo ou armazená-lo.

A função `UPPER()` é a ferramenta ideal para essa tarefa, pois converte
todo o conteúdo de uma variável para letras maiúsculas.

### Exemplo com Requisição HTTP e JSON

``` ael
context integracao-externa {
    _s => {
        Answer();

        // Faz uma requisição GET a uma API externa e armazena o resultado em 'JSON_RESULT'
        // Exemplo de resposta JSON: {"status":"sucesso", "codigo_do_cliente":"123"}
        Set(JSON_RESULT=${CURL(http://exemplo.com/api/status)});
        
        // Usa a função JSON_DECODE para extrair o valor da chave 'status' e já converte para maiúsculas
        Set(STATUS_PADRONIZADO=${UPPER(${JSON_DECODE(${JSON_RESULT},status)})});
        
        // Agora você pode comparar a variável padronizada com segurança
        if (${STATUS_PADRONIZADO} == "SUCESSO") {
            Verbose(1, "A API retornou um status de sucesso!");
            Playback(sucesso);
        } else {
            Verbose(1, "A API retornou um status de erro.");
            Playback(erro);
        }

        Hangup();
    }
}
```

## 2.6 - Variáveis de Atributos do Canal e CDR Customizado

Além das variáveis de informação, existem variáveis que alteram o
comportamento do canal e permitem adicionar dados personalizados ao
registro de detalhe de chamada (CDR).

| Variável | Descrição | Exemplo de Uso |
|----|----|----|
| **`PICKUP_CHANNEL`** | Define o canal específico que o agente deseja "pegar" (transferir). Usado para atender uma chamada que está tocando em outro ramal. | `Set(PICKUP_CHANNEL=PJSIP/100);` |
| **`PICKUPMARK`** e **`PICKUPGROUP`** | Definem o grupo de atendimento. Um agente pode atender a chamada de outro ramal no mesmo grupo usando `*8`. | `Set(PICKUPMARK=vendas);` |
| **`DTMF_MODE`** | Muda o modo de detecção de DTMF (ex: `rfc2833`, `inband`, `auto`). | `Set(DTMF_MODE=inband);` |
| **`MUSICCLASS`** | Define a classe de Música em Espera (MoH) que será usada no canal. | `Set(MUSICCLASS=geral);` |
| **`CDR(userfield)`** | Permite inserir dados customizados na última coluna do registro CDR (Call Detail Record), que fica vazia por padrão. | `Set(CDR(userfield)=suporte_tecnico);` |

### Exemplo Prático: Atendimento de Chamada Específica com PICKUP_CHANNEL

Imagine que você deseja que um agente, ao discar uma extensão
específica, atenda uma chamada que está tocando em outro ramal.

``` ael
context atendimento-personalizado {
    _800 => {
        Answer();
        
        // 1. Define o canal específico que o agente quer "pegar".
        // O ramal PJSIP/100 é o que está tocando e precisa ser atendido.
        Set(PICKUP_CHANNEL=PJSIP/100);
        
        // 2. Transfere a chamada para o canal definido em PICKUP_CHANNEL.
        // A aplicação Pickup() vai procurar um canal tocando e "atendê-lo".
        Pickup();
        
        // 3. Se a chamada for atendida, a execução continua aqui.
        Verbose(1, "Chamada do canal ${PICKUP_CHANNEL} atendida com sucesso.");
        
        // 4. Se a chamada não for atendida (ex: o ramal 100 parou de tocar), o dialplan continua e a chamada pode ser encerrada.
        Hangup();
    }
}
```

## Conclusão

O domínio das variáveis é a base para a criação de dialplans dinâmicos e
inteligentes. Ao entender como elas funcionam e como interagir com as
variáveis especiais do Asterisk, você ganha a capacidade de rotear
chamadas com base em informações valiosas, como o número do chamador, o
status da chamada ou a data e hora. No próximo capítulo, exploraremos
como usar essas informações em estruturas de controle de fluxo para
tomar decisões complexas.

[Voltar para o Índice](index.html)
