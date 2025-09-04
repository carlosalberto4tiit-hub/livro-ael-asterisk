# Anexo B: Projeto PBX Corporativo Avançado

------------------------------------------------------------------------

Este é o projeto que consolida todos os conceitos abordados no guia. Ele
representa a construção de um PBX virtual robusto, seguro e altamente
adaptável, digno de um ambiente corporativo.

**Objetivo:** Construir um PBX que:

1.  Roteia chamadas de entrada de forma inteligente.
2.  Verifica a autenticidade e o status VIP do chamador usando um banco
    de dados externo.
3.  Apresenta um menu de IVR que muda conforme o horário de expediente,
    usando lógica de roteamento otimizada.
4.  Gerencia filas de atendimento com limitação de concorrência e música
    de espera personalizada.
5.  Registra cada evento e a finalização da chamada com **CDR** e
    **CEL**.
6.  Garante a segurança com uma lista negra de chamadores.

### Estrutura de Arquivos do Projeto

``` text
/etc/asterisk/
├── extensions.ael
├── dialplan/
│   ├── globals.ael
│   ├── entradas.ael
│   ├── ivr-inteligente.ael
│   ├── filas-avancadas.ael
│   ├── seguranca.ael
│   ├── log-handler.ael
│   ├── db-functions.ael
```

**Arquivo: `extensions.ael`**  
O ponto de entrada do seu *dialplan*, que inclui todos os outros
arquivos.

``` ael
// extensions.ael
#include "dialplan/globals.ael";
#include "dialplan/seguranca.ael";
#include "dialplan/entradas.ael";
#include "dialplan/ivr-inteligente.ael";
#include "dialplan/filas-avancadas.ael";
#include "dialplan/log-handler.ael";
#include "dialplan/db-functions.ael";

context default {
    include seguranca;
}
```

**Arquivo: `dialplan/globals.ael`**  
Variáveis globais que controlam o fluxo do sistema.

``` ael
// dialplan/globals.ael
globals {
    Set(HORA_ABERTURA=09);
    Set(HORA_FECHAMENTO=18);
    Set(FILA_VENDAS=vendas);
    Set(FILA_SUPORTE=suporte);
    Set(TRUNK_GROUP=saida);
    Set(TRUNK_LIMIT=5);
}
```

**Arquivo: `dialplan/seguranca.ael`**  
Primeira camada de segurança, que verifica a lista negra.

``` ael
// dialplan/seguranca.ael
context seguranca {
    _X. => {
        // Usa a funcao BLACKLIST para verificar o numero
        if (${BLACKLIST()}) {
            Verbose(1, "Chamada de numero ${CALLERID(num)} na lista negra. Desligando.");
            Playback(numero-na-lista-negra);
            Hangup();
        }
        // Se nao estiver na blacklist, vai para a proxima etapa de entrada
        Goto(entradas-principais, s, 1);
    }
}
```

**Arquivo: `dialplan/entradas.ael`**  
O núcleo do roteamento inteligente. Ele usa `ODBC` para identificar
clientes VIP e \`GotoIfTime\` para rotear com base no horário.

``` ael
// dialplan/entradas.ael
context entradas-principais {
    _s => {
        Answer();
        
        // Atribui o handler de desligamento para registrar a chamada no log
        Set(CHANNEL(hangup_handler) = "log-handler,s,1");

        // Checa se o numero e um cliente VIP no banco de dados
        Set(IS_VIP=${ODBC_SQL(asterisk_db, SELECT is_vip FROM clientes WHERE numero = '${CALLERID(num)}' LIMIT 1)});

        // Se o cliente for VIP, define uma variavel no canal master
        if (${IS_VIP} == "1") {
            Set(MASTER(IS_VIP_CLIENTE)=1);
            Verbose(1, "Cliente VIP detectado: ${CALLERID(num)}");
        }

        // Usa a funcao GotoIfTime para roteamento inteligente
        GotoIfTime(${GLOBAL(HORA_ABERTURA)}-${GLOBAL(HORA_FECHAMENTO)},mon-fri,*,*?ivr-inteligente,s,1);
        
        // Se a chamada chegar aqui, e porque esta fora do horario de expediente
        Playback(fora-do-horario-expediente);
        Hangup();
    }
}
```

**Arquivo: `dialplan/ivr-inteligente.ael`**  
O menu de IVR que se adapta ao status do cliente.

``` ael
// dialplan/ivr-inteligente.ael
context ivr-inteligente {
    _s => {
        // Checa a variavel do canal MASTER para saber se o cliente e VIP
        if (${MASTER(IS_VIP_CLIENTE)} == "1") {
            Playback(saudacao-vip);
            // Direciona clientes VIP diretamente para a fila de suporte
            Goto(filas-avancadas, suporte, 1);
        } else {
            Playback(saudacao-normal);
        }
        
        // Lógica de menu normal para clientes nao VIP
        Read(OPCAO, menu-opcoes-normais, 1);
        
        switch(${OPCAO}) {
            case '1':
                Goto(filas-avancadas, vendas, 1);
                break;
            case '2':
                Goto(filas-avancadas, suporte, 1);
                break;
            default:
                Playback(opcao-invalida);
                Hangup();
                break;
        }
    }
}
```

**Arquivo: `dialplan/filas-avancadas.ael`**  
Gerenciamento de filas com limitação de concorrência.

``` ael
// dialplan/filas-avancadas.ael
context filas-avancadas {
    [vendas]
    _s => {
        Set(GROUP() = "${GLOBAL(FILA_VENDAS)}");
        if (${GROUP_COUNT(${GLOBAL(FILA_VENDAS)})} >= 10) {
            Playback(fila-cheia);
            Hangup();
        }
        Queue(${GLOBAL(FILA_VENDAS)}, tT);
        Hangup();
    }
    
    [suporte]
    _s => {
        Set(GROUP() = "${GLOBAL(FILA_SUPORTE)}");
        if (${GROUP_COUNT(${GLOBAL(FILA_SUPORTE)})} >= 5) {
            Playback(fila-cheia);
            Hangup();
        }
        Queue(${GLOBAL(FILA_SUPORTE)}, tT);
        Hangup();
    }
}
```

**Arquivo: `dialplan/log-handler.ael`**  
O `hangup_handler` que registra os dados da chamada, incluindo
informações detalhadas de CDR e CEL.

```` ael
// dialplan/log-handler.ael
context log-handler {
    _s => {
        // Armazena dados no CDR
        Set(CDR(motivo_finalizacao) = "${HANGUPCAUSE}");
        Set(CDR(duracao_total) = "${BILLSEC}");
        
        // Se a chamada for transferida, forca um novo registro CDR
        if (${TRANSFERER} != "") {
            ResetCDR();
        }
        
        // Usa o CEL para registrar um evento de desligamento com detalhes
        CELGenUserEvent(CHAMADA_FINALIZADA, "CallerID=${CALLERID(num)}", "Duracao=${BILLSEC}", "HangupCause=${HANGUPCAUSE}");
        
        // Grava no log do sistema
        Verbose(1, "Log de chamada finalizado. Duração: ${BILLSEC}s.");
    }
}
```
````

**Arquivo: `dialplan/db-functions.ael`**  
Funções de criptografia e codificação para uso em cenários de segurança.

``` ael
// dialplan/db-functions.ael
context db-functions {
    [criptografar-dados]
    _s => {
        Set(CHAVE_AES="senha-muito-secreta");
        Set(DADO_SEN=${EXTEN});
        
        Set(DADO_CRIPTOGRAFADO=${AES_ENCRYPT(${DADO_SEN}, ${CHAVE_AES})});
        
        Verbose(1, "Dado criptografado: ${DADO_CRIPTOGRAFADO}");
        
        // Em um cenario real, voce passaria DADO_CRIPTOGRAFADO via AGI ou outro metodo
        Hangup();
    }
}
```

[Voltar para o Índice](index.html)
