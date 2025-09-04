# Capítulo 3: Fluxo de Controle e Tomada de Decisão

------------------------------------------------------------------------

## 3.1 - O que é Fluxo de Controle?

O fluxo de controle de um *dialplan* define a ordem em que as aplicações
são executadas. Ele permite que o Asterisk tome decisões com base em
variáveis, dados do usuário ou o estado da chamada, direcionando o fluxo
para diferentes caminhos. As principais estruturas de controle do AEL
são `if`, `switch` e `while`.

## 3.2 - Condicionais com `if` e `switch`

Estas estruturas permitem que você execute blocos de código
seletivamente, dependendo de uma condição ser verdadeira.

### Usando `if` para decisões simples

``` ael
if (condicao) {
    // comandos se a condição for verdadeira
} else {
    // comandos se a condição for falsa (opcional)
}
```

#### Exemplos de uso: Status de chamada

``` ael
context status-da-chamada {
    _X. => {
        // Tenta ligar para o ramal
        Dial(PJSIP/${EXTEN}, 30, Tt);
        
        // Checa se a chamada foi atendida
        if (${DIALSTATUS} == "ANSWER") {
            Verbose(1, "A chamada para ${EXTEN} foi atendida.");
        } else {
            Verbose(1, "A chamada para ${EXTEN} não foi atendida ou estava ocupada.");
        }
        
        Hangup();
    }
}
```

### Usando `switch` para múltiplas condições

``` ael
switch (variavel) {
    case 'valor1':
        // comandos
        break;
    case 'valor2':
        // comandos
        break;
    default:
        // comandos (opcional)
        break;
}
```

#### Exemplos de uso: Menu de IVR

``` ael
context menu-ivr {
    _s => {
        Answer();
        Set(TIMEOUT(response)=5);
        
        // Pede para o usuário digitar uma opção (1, 2 ou 3)
        Read(OPCAO, menu-principal);
        
        switch(${OPCAO}) {
            case '1':
                Verbose(1, "Opção 1 selecionada: Falar com vendas.");
                Dial(PJSIP/vendas);
                break;
            case '2':
                Verbose(1, "Opção 2 selecionada: Falar com suporte.");
                Dial(PJSIP/suporte);
                break;
            case '3':
                Verbose(1, "Opção 3 selecionada: Gravar mensagem.");
                VoiceMail(u200);
                break;
            default:
                Playback(opcao-invalida);
                Goto(menu-ivr, s, 1);
                break;
        }
        Hangup();
    }
}
```

## 3.3 - Loops com `while`

O loop `while` repete um bloco de código enquanto uma condição é
verdadeira.

#### Criando loops para repetição

``` ael
while (condicao) {
    // comandos
}
```

É essencial garantir que a condição eventualmente se torne falsa para
evitar um loop infinito.

#### Exemplos de uso: Autenticação de senha

``` ael
context autenticacao-senha {
    _s => {
        Answer();
        Set(SENHA_CORRETA=1234);
        Set(TENTATIVAS=0);
        
        while (${TENTATIVAS} < 3) {
            // Toca o prompt de senha
            Set(TIMEOUT(response)=5);
            Read(SENHA_DIGITADA, digite-sua-senha, 4);
            
            if (${SENHA_DIGITADA} == ${SENHA_CORRETA}) {
                Playback(senha-correta);
                Verbose(1, "Autenticacao bem-sucedida!");
                Goto(contexto-principal, s, 1);
            } else {
                Playback(senha-incorreta-tente-novamente);
                Set(TENTATIVAS=${MATH(${TENTATIVAS} + 1)});
            }
        }
        
        // Se as tentativas acabarem
        Playback(tentativas-excedidas);
        Hangup();
    }
}
```

### Exemplo Prático: Atendimento de Chamada em Grupo Dinâmico

Este é um exemplo mais completo de como usar o loop `while` para criar
uma lógica de atendimento de chamada dinâmica. Diferente do exemplo
simples de `PICKUP_CHANNEL` que atende um ramal fixo, esta abordagem
lista todos os canais do PABX e procura um que esteja tocando e faça
parte de um grupo de atendimento específico (`pickupgroup`). Isso é
ideal para o cenário de "atendimento de chamadas tocando" (group pickup)
de forma inteligente e escalável.

``` ael
context atendimento-dinamico {
    // Extensão para acionar a busca por um canal tocando
    _800 => {
        Answer();
        Verbose(1, "Iniciando busca por canais tocando...");
        
        Set(CANAL_ENCONTRADO=""); // Variável para armazenar o canal a ser atendido
        Set(LISTA_CANAIS=${CHANNEL(all)}); // Coleta todos os canais ativos no PABX
        
        // Loop que percorre a lista de canais, um por um
        Set(INDICE=0);
        // Usa a função LEN() para saber quantos canais existem na lista
        Set(TOTAL_CANAIS=${LEN(${LISTA_CANAIS})});
        
        // O loop continua enquanto houver canais a serem verificados
        while(${INDICE} < ${TOTAL_CANAIS}) {
            // Usa a função CUT() para obter o canal atual com base no índice
            Set(local_canal=${CUT(LISTA_CANAIS, ',', ${INDICE})});
            
            // Valida se o canal faz parte do nosso grupo de atendimento
            if (${CHANNEL(${local_canal},pickupgroup)} == "vendas") {
                // E se o canal está em estado de toque
                if (${CHANNEL(${local_canal},ringing)} == 1) {
                    Set(CANAL_ENCONTRADO=${local_canal});
                    Verbose(1, "Canal em toque encontrado: ${CANAL_ENCONTRADO}.");
                    break; // Sai do loop
                }
            }
            Set(INDICE=${MATH(${INDICE}+1)}); // Incrementa o índice para o próximo canal
        }
        
        // Se um canal foi encontrado, tenta atendê-lo
        if ("${CANAL_ENCONTRADO}" != "") {
            Verbose(1, "Tentando atender o canal: ${CANAL_ENCONTRADO}");
            // A aplicação Pickup() usa a variável PICKUP_CHANNEL para atender o canal
            Set(PICKUP_CHANNEL=${CANAL_ENCONTRADO});
            Pickup();
            
            // Verifica o status da tentativa
            if (${PICKUPSTATUS} == "SUCCESS") {
                Verbose(1, "Chamada atendida com sucesso.");
            } else {
                Verbose(1, "Falha ao atender o canal ${CANAL_ENCONTRADO}.");
            }
        } else {
            // Nenhum canal tocando foi encontrado
            Playback(sem-chamadas-tocando);
        }
        
        Hangup();
    }
}
```

## Conclusão

Parabéns por dominar o fluxo de controle! Agora você sabe como usar as
estruturas `if`, `switch` e `while` para criar *dialplans* mais
inteligentes, que se adaptam a diferentes cenários e entradas do
usuário. A habilidade de tomar decisões é o que transforma um roteamento
básico em uma solução de voz dinâmica e interativa.

No próximo capítulo, vamos explorar como você pode reutilizar blocos de
código para tornar seu *dialplan* mais limpo, organizado e fácil de
manter, utilizando macros e funções.

[Voltar para o Índice](index.html)
