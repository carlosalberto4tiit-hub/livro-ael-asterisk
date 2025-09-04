# Capítulo 1: Introdução e Fundamentos do AEL

------------------------------------------------------------------------

## Prefácio

Bem-vindo ao **"AEL - Guia Definitivo e Prático para o Asterisk"**. Este
livro foi meticulosamente elaborado para ser o seu recurso abrangente e
indispensável na jornada de dominar o **AEL (Asterisk Extension
Language)**. Se você já se sentiu intimidado pela complexidade de um
*dialplan* em `extensions.conf` ou busca uma maneira mais lógica e
organizada de construir suas soluções de telefonia, este guia é para
você. Nosso objetivo é levá-lo de um usuário iniciante a um
desenvolvedor de *dialplans* avançado, capaz de criar sistemas de
comunicação robustos e de fácil manutenção.

### O que é AEL?

O AEL é uma poderosa linguagem de script de alto nível projetada para o
Asterisk, oferecendo uma alternativa programável à sintaxe tradicional
do `extensions.conf`. Ele introduz conceitos como estruturas de controle
(`if/else`, `switch`, `while`), funções e macros, permitindo que o
*dialplan* seja escrito de forma mais intuitiva, legível e modular. Ao
invés de uma sequência linear de comandos, o AEL transforma o seu
*dialplan* em código, facilitando a depuração e a colaboração. A
semelhança com linguagens de programação populares como C ou JavaScript
torna a curva de aprendizado mais suave para aqueles com experiência em
desenvolvimento.

### AEL: Uma Linguagem Compilada para o Dialplan

É fundamental entender que o AEL não é interpretado em tempo real a cada
chamada. Ele atua como uma "meta-linguagem" de alto nível. Quando você
inicia o Asterisk ou emite um comando de recarga (como `ael reload` ou
`dialplan reload`), o Asterisk lê o arquivo `extensions.ael`, o compila
e o traduz para a representação interna do dialplan, similar ao que
seria escrito no `extensions.conf`. É essa versão compilada que o
Asterisk realmente executa. Você pode inspecionar este resultado no
console do Asterisk com o comando `dialplan show <contexto>`, o que é
uma excelente ferramenta para depuração, permitindo que você veja
exatamente como a sua lógica AEL foi traduzida para as prioridades e
extensões tradicionais. O AEL não fica na memória como um script a ser
interpretado; ele é processado e a lógica é armazenada de forma
otimizada para a execução do Asterisk.

### Por que usar AEL?

A principal razão para migrar para o AEL é a **manutenibilidade e
escalabilidade**. À medida que um *dialplan* cresce, o `extensions.conf`
pode se tornar um emaranhado de linhas e `goto`s, tornando qualquer
alteração uma tarefa arriscada e propensa a erros. O AEL resolve isso ao
permitir que você defina a lógica de negócio de forma clara e
reutilizável. Você pode criar blocos de código que podem ser chamados em
múltiplos pontos, garantindo consistência e reduzindo a chance de erros.
Além disso, a capacidade de dividir o código em múltiplos arquivos e
incluir contextos de forma seletiva transforma a gestão de grandes
projetos de telefonia de uma tarefa desafiadora para uma prática
organizada e eficiente.

### Comparativo: AEL vs. Dialplan tradicional (extensions.conf)

| Característica | AEL (extensions.ael) | Dialplan Tradicional (extensions.conf) |
|----|----|----|
| **Sintaxe** | Estrutura de programação com `{}` e `;`. | Estrutura INI com `=>` e `,`. |
| **Legibilidade** | Alta. A lógica de programação é clara e evidente. | Baixa. Se torna complexo em *dialplans* grandes. |
| **Reutilização** | Excelente. Usa **macros** e **funções**. | Limitada. Usa `macros`, mas com sintaxe menos flexível. |
| **Manutenção** | Fácil. Código é modular, separado em arquivos. | Difícil. Alterações podem impactar outras partes do código. |
| **Recursos** | Suporte a `if/else`, `switch`, `while`. | Baseado em prioridades e `goto`. |
| **Debugging** | Mais simples. Lógica de controle clara. | Complexo. Rastrear o fluxo de `goto`s pode ser demorado. |

### Pré-requisitos

Para acompanhar este guia, é essencial ter um conhecimento básico do
Asterisk e da sua funcionalidade. A familiaridade com a linha de comando
do Linux e um editor de texto será de grande ajuda. A sintaxe do AEL é
inspirada em linguagens de programação populares, mas a lógica é simples
o suficiente para ser compreendida mesmo sem experiência em
desenvolvimento.

------------------------------------------------------------------------

## Capítulo 1: Fundamentos do AEL

### 1.1 - A Estrutura Básica do Arquivo AEL

O AEL organiza o *dialplan* em uma estrutura hierárquica clara. O
arquivo principal, `extensions.ael`, serve como a espinha dorsal,
contendo os **contextos** que, por sua vez, agrupam as **extensões**.

#### Definindo contextos

Um **contexto** é um contêiner lógico que agrupa extensões relacionadas.
Ele é a primeira linha de defesa para rotear chamadas. Uma chamada que
chega ao Asterisk é direcionada a um contexto específico, e a partir
daí, o Asterisk procura uma extensão que corresponda ao número discado.

A sintaxe para criar um contexto é simples:

``` ael
context nome_do_contexto {
    // Extensões e lógica de discagem vão aqui
}
```

É uma boa prática usar nomes descritivos para contextos, como
`entradas-externas`, `ramais-internos` ou `menu-ivr`.

#### Criando extensões

Uma **extensão** é a entidade que o Asterisk "escuta". Quando uma
chamada chega a um contexto e o número discado corresponde a uma
extensão, os comandos definidos para essa extensão são executados.

A sintaxe de uma extensão no AEL é:

``` ael
extensao => {
    // Aplicações e comandos do dialplan
}
```

#### Padrões de Discagem (Pattern Matching)

O AEL suporta padrões de discagem, que permitem que uma única extensão
corresponda a múltiplos números ou sequências de caracteres. A sintaxe
utiliza o sublinhado (`_`) como prefixo para indicar um padrão.

- **`_XXX`**: Corresponde a qualquer número de 3 dígitos (ex: 100, 101,
  102). O `X` representa qualquer dígito de 0-9.
- **`_9XXXX`**: Corresponde a qualquer número de 5 dígitos que começa
  com 9.
- **`_ZXX`**: Corresponde a qualquer número de 3 dígitos começando com
  9, 8 ou 7.
- **`_[1-5]XX`**: Corresponde a qualquer número de 3 dígitos que comece
  com 1, 2, 3, 4 ou 5.
- **`_X.`**: Corresponde a qualquer número de qualquer tamanho. O ponto
  (`.`) representa um ou mais caracteres.
- **`_X!`**: Também corresponde a um ou mais caracteres, mas é um
  **curinga de último recurso**. Ele tem a menor prioridade de
  correspondência e só é usado se nenhum outro padrão mais específico
  for encontrado.
- **`_N`**: Corresponde a qualquer dígito de 2 a 9.
- **`_Z`**: Corresponde a qualquer dígito de 1 a 9.

#### Padrões de Discagem Alfanuméricos

Além de dígitos, o Asterisk também pode corresponder a caracteres
alfanuméricos, o que é extremamente útil para a criação de dialplans
dinâmicos ou para a integração com sistemas externos que utilizam
identificadores de texto.

- **`_a`**: Corresponde a uma letra minúscula (a-z).
- **`_A`**: Corresponde a uma letra maiúscula (A-Z).
- **`_c`**: Corresponde a um caracter alfanumérico minúsculo.
- **`_C`**: Corresponde a um caracter alfanumérico maiúsculo.
- **`_#`**: Corresponde ao caractere \`#\` (cerquilha).

**Exemplo de padrão alfanumérico avançado:**

Em um cenário de rastreamento de campanhas, uma chamada pode chegar com
uma extensão no formato `CAMPANHA-0001`. Você pode usar um padrão de
qualquer tamanho para capturar os dados:

``` ael
context rastreamento-campanhas {
    // Corresponde a qualquer entrada que comece com uma letra maiúscula e tenha pelo menos um caractere
    _C.! => {
        // A sintaxe CUT() é usada para extrair a campanha e o ID
        Set(EXTENSAO_RECEBIDA=${EXTEN});
        Set(CAMPANHA=${CUT(EXTENSAO_RECEBIDA, -, 1)});
        Set(ID_CHAMADA=${CUT(EXTENSAO_RECEBIDA, -, 2)});

        Verbose(1, "Chamada da Campanha: ${CAMPANHA}, ID: ${ID_CHAMADA}");
        // Lógica de roteamento da chamada com base nas variáveis
        Dial(PJSIP/agente-da-${CAMPANHA});
        Hangup();
    }
}
```

#### Tratamento de Chamadas por Caller ID

O Asterisk permite restringir uma extensão para que ela só seja ativada
se a chamada for originada de um Caller ID específico. A sintaxe é
`extensao/callerid`. Isso é uma forma eficiente de criar "portas" de
entrada seguras para o seu dialplan.

**Exemplo de Caller ID como validador:**

``` ael
context acesso-privilegiado {
    // Esta extensão só será processada se o número discado for '3000' E o Caller ID for '2000'
    _3000/2000 => {
        Verbose(1, "Acesso concedido para o administrador.");
        Answer();
        Playback(acesso-concedido);
        // ... Lógica para um menu de administrador ...
        Hangup();
    }

    // Se a chamada for para '3000' mas com outro Caller ID, esta extensão será usada
    _3000 => {
        Verbose(1, "Acesso negado para o numero ${CALLERID(num)}");
        Playback(acesso-negado);
        Hangup();
    }
}
```

#### Extensões Especiais de Controle de Fluxo

O Asterisk utiliza extensões especiais, com nomes reservados, para
gerenciar o fluxo de chamadas de forma implícita. As mais importantes
são:

- **`a`**: A extensão "assistente" é ativada quando o chamador pressiona
  a tecla de asterisco (\*) durante a gravação de uma mensagem de voz.
- **`e`**: A extensão de "exceção" (Exception Catchall) atua como um
  tratamento de erro centralizado para falhas de \`i\`, \`t\` e \`T\`,
  caso não existam extensões específicas para eles.
- **`h`** (hangup): Executa ações de limpeza ou registro quando a
  chamada é desligada pelo usuário ou pelo sistema.
- **`i`** (invalid): É acionada se o Asterisk não encontrar uma extensão
  correspondente aos dígitos discados pelo usuário.
- **`o`**: A extensão de "operador" é ativada quando um chamador
  pressiona a tecla zero (0) durante a gravação de uma mensagem de voz.
- **`s`** (start): É a extensão padrão de entrada para um contexto,
  sendo o ponto de partida para chamadas analógicas ou ao ser utilizada
  em macros.
- **`t`** (timeout): É executada quando o chamador não digita nada
  dentro do tempo limite definido por aplicações como \`Background()\`
  ou \`WaitExten()\`.
- **`T`** (Absolute timeout): É executada quando o tempo limite
  "absoluto" de uma chamada é atingido, independentemente do que o
  usuário esteja fazendo.

Exemplo de contexto com extensões:

``` ael
context comunicacao-geral {
    
    // Extensão para o ramal 101, com saudação específica
    101 => {
        Answer();
        Playback(ola-ramal-101);
        Hangup();
    }
    
    // Extensão de padrão para qualquer ramal de 3 dígitos, exceto o 101
    _1XX => {
        Verbose(1, "Tentando ligar para o ramal ${EXTEN}");
        Dial(PJSIP/${EXTEN}, 20); // Tenta a chamada com timeout de 20s
        
        // Verifica o status do Dial
        if (${DIALSTATUS} == "BUSY") {
            Playback(ramal-ocupado);
        } else if (${DIALSTATUS} == "NOANSWER") {
            Voicemail(default, ${EXTEN});
        }
        Hangup();
    }
}
```

Neste exemplo, o **Asterisk primeiro tentará corresponder à extensão
exata `101`**. Se a discagem for para, por exemplo, `102`, que não tem
uma extensão exata, ele então procurará um padrão, e a extensão `_1XX`
será usada. A lógica de `if/else` adiciona inteligência ao roteamento,
enviando a chamada para a caixa postal se não houver resposta.

#### A importância da prioridade

Ao contrário do `extensions.conf` onde a prioridade de cada linha deve
ser definida explicitamente (ex: `exten => 100,1,Answer()`...), no AEL a
prioridade é **implícita**. A ordem dos comandos dentro do bloco da
extensão define a prioridade. O primeiro comando tem prioridade 1, o
segundo tem 2, e assim por diante. Isso torna o código mais limpo, fácil
de ler e natural, eliminando a necessidade de numerar cada linha.

Exemplo de prioridade implícita:

``` ael
context prioridade-exemplo {
    100 => {
        // Prioridade 1: Atende a chamada.
        Answer(); 
        
        // Prioridade 2: Define uma variável.
        Set(STATUS_CHAMADA="Iniciada");
        
        // Prioridade 3: Toca um áudio.
        Playback(bem-vindo); 
        
        // Prioridade 4: Desliga a chamada.
        Hangup();
    }
}
```

#### O comando `include` e a organização do código

O comando `include` é a base da modularização do AEL. Ele permite que
você inclua o conteúdo de outro contexto ou de um arquivo inteiro,
criando uma estrutura de projeto organizada.

**Incluindo um contexto**:

``` ael
context entrada-principal {
    include ramais-internos; // Inclui todas as extensões do contexto 'ramais-internos'
    include servicos-ivr;
    
    // Outras extensões neste contexto podem ser definidas aqui
    _190 => {
        Verbose(1, "Ligacao de emergencia");
        Dial(PJSIP/911@servico-de-emergencia);
    }
}
```

**Incluindo um arquivo**:

``` ael
// Arquivo principal: extensions.ael

// Inclui arquivos de dialplan de subdiretórios
#include "dialplan/ramais.ael";
#include "dialplan/ivr.ael";
#include "dialplan/filas.ael";

context entrada-geral {
    // ...
    include ivr-principal;
    include servicos-externos;
}
```

Essa abordagem permite organizar seu projeto em múltiplos arquivos, como
`ramais.ael`, `filas.ael`, `ivr.ael`, etc., tornando a manutenção de
projetos grandes muito mais gerenciável.

### 1.2 - Sintaxe e Nomenclatura

A sintaxe do AEL é uma das suas maiores vantagens, pois se alinha com a
lógica de programação, tornando o aprendizado mais intuitivo.

#### Sintaxe básica

- **Blocos de código**: Delimitados por chaves `{}`. Usados para
  contextos, extensões, `if`, `switch`, `while`, e macros.
- **Final de instrução**: Cada comando, aplicação ou atribuição deve ser
  finalizado com um ponto e vírgula `;`. A falta de um ponto e vírgula é
  um erro comum de sintaxe.

``` ael
context sintaxe-exemplo {
    _XXX => {
        Answer();
        Verbose(1, "Chamada para o ramal ${EXTEN}");
        Dial(PJSIP/${EXTEN});
        Hangup();
    }
}
```

#### Comentários de linha e de bloco

Comentários são essenciais para documentar e tornar o código
compreensível.

- **Comentário de linha**: Começa com `//`.
- **Comentário de bloco**: Começa com `/*` e termina com `*/`.

``` ael
context comentarios-exemplo {
    _1XX => {
        // Este comando atende a chamada antes de qualquer outra ação.
        Answer(); 
        
        /* * O comando Dial tenta ligar para o ramal
         * e usa a variável ${EXTEN} que contém o número discado.
         * O tempo limite de 20 segundos evita que a chamada fique presa.
         */
        Dial(PJSIP/${EXTEN}, 20);
        
        // Se a chamada não for atendida, o comando Hangup() é executado
        Hangup();
    }
}
```

[Voltar para o Índice](index.html)
