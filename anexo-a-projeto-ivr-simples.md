# Anexo A: Projeto de IVR Simples e Fila de Atendimento

------------------------------------------------------------------------

Este projeto simula um sistema de atendimento telefônico para uma
pequena empresa, com um menu de IVR, uma fila de atendimento e a opção
de deixar um recado. Ele demonstra como a modularidade do AEL permite
organizar o dialplan de forma lógica e eficiente.

**Estrutura de Arquivos:**

``` text
/etc/asterisk/
├── extensions.ael
├── dialplan/
│   ├── entradas.ael
│   ├── menus.ael
│   ├── filas.ael
│   └── voicemail.ael
```

#### Arquivo principal: `extensions.ael`

Este é o ponto de entrada do seu dialplan, que inclui todos os outros
arquivos para que o Asterisk os carregue.

``` ael
// Arquivo principal: extensions.ael

#include "dialplan/entradas.ael";
#include "dialplan/menus.ael";
#include "dialplan/filas.ael";
#include "dialplan/voicemail.ael";

context default {
    include entradas-principais;
}
```

#### Arquivo: `dialplan/entradas.ael`

Este arquivo lida com as chamadas de entrada e as redireciona para o
menu principal do IVR.

``` ael
context entradas-principais {
    _s => {
        Answer();
        Set(TIMEOUT(response)=5);
        
        // Redireciona a chamada para o menu principal
        Goto(menu-ivr-principal, s, 1);
    }
}
```

#### Arquivo: `dialplan/menus.ael`

O coração do sistema de IVR. Ele interage com o usuário, reproduz o menu
e processa a opção digitada.

``` ael
context menu-ivr-principal {
    _s => {
        Playback(menu-boas-vindas);
        
        // Loop para o menu
        while (${TENTATIVAS_MENU} < 3) {
            Set(TIMEOUT(response)=5);
            Read(OPCAO, por-favor-escolha, 1);
            
            switch (${OPCAO}) {
                case '1':
                    Goto(fila-vendas, s, 1);
                    break;
                case '2':
                    Goto(fila-suporte, s, 1);
                    break;
                case '3':
                    Goto(deixar-recado, s, 1);
                    break;
                default:
                    Playback(opcao-invalida);
                    Set(TENTATIVAS_MENU=${MATH(${TENTATIVAS_MENU} + 1)});
                    break;
            }
        }
        
        Playback(menu-nao-entendemos);
        Goto(deixar-recado, s, 1);
    }
}
```

#### Arquivo: `dialplan/filas.ael`

Este arquivo gerencia as filas de atendimento. As chamadas são
direcionadas para a fila apropriada com base na opção do IVR.

``` ael
context fila-vendas {
    _s => {
        Answer();
        Set(QUEUE_WAIT_MUSIC=musica-de-espera-vendas);
        Queue(vendas, tT);
        
        if (${QUEUESTATUS} == "TIMEOUT") {
            Playback(sem-atendentes);
            Goto(deixar-recado, s, 1);
        }
        
        Hangup();
    }
}

context fila-suporte {
    _s => {
        Answer();
        Set(QUEUE_WAIT_MUSIC=musica-de-espera-suporte);
        Queue(suporte, tT);
        
        if (${QUEUESTATUS} == "TIMEOUT") {
            Playback(sem-atendentes);
            Goto(deixar-recado, s, 1);
        }
        
        Hangup();
    }
}
```

#### Arquivo: `dialplan/voicemail.ael`

O contexto de caixa postal que recebe a mensagem do usuário.

``` ael
context deixar-recado {
    _s => {
        Playback(gravando-mensagem);
        Voicemail(default, 200); // 200 é o ramal da caixa postal
        Hangup();
    }
}
```

Este projeto demonstra a modularidade, o uso de `include`s, `switch`
para o menu, `while` para repetição e a aplicação `Queue` para o
gerenciamento de chamadas. Além disso, as chamadas para a aplicação
`Dial()` foram atualizadas para o uso do \`PJSIP/\`, alinhando com as
boas práticas modernas.

[Voltar para o Índice](index.html)
