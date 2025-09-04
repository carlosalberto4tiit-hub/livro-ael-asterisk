# Capítulo 4: Reutilização e Modularidade do Código

------------------------------------------------------------------------

A modularidade é o grande diferencial do AEL. **Macros** e **Funções**
são a chave para eliminar a repetição de código e tornar seu dialplan
escalável e de fácil manutenção.

## 4.1 - Macros

Uma **macro** é um bloco de código reutilizável que pode ser chamado de
qualquer lugar dentro do seu dialplan. Ela é ideal para agrupar uma
sequência de ações que se repetem em diferentes extensões.

### Definindo e Chamando Macros

A sintaxe para definir uma macro é:

``` ael
macro nome_da_macro(arg1, arg2, ...) {
    // Comandos aqui
}
```

Para chamar uma macro, você pode usar a aplicação **`exec`** ou, de
forma mais compacta, preceder o nome da macro com um e-comercial
(\`&\`).

``` ael
context macro-exemplo {
    100 => {
        Answer();
        // Usando a sintaxe de e-comercial
        &dial_e_grava(101, "vendas");
        Hangup();
    }
}
```

### Passando Argumentos para Macros

Argumentos tornam as macros flexíveis. Eles são acessados dentro da
macro como variáveis locais, o que permite que a mesma lógica seja
aplicada a diferentes valores.

``` ael
// Macro para gravar e fazer uma chamada
macro dial_e_grava(ramal, setor) {
    Set(ARQUIVO_GRAVACAO=gravacao-${ramal}-${STRFTIME(${EPOCH},,%Y%m%d%H%M%S)});
    Monitor(wav, ${ARQUIVO_GRAVACAO});
    Verbose(1, "Iniciando chamada para o ramal ${ramal} do setor ${setor}");
    Dial(PJSIP/${ramal}, 30, Tt);
    StopMonitor();
}

context entrada {
    _1XX => {
        // Usa a macro para ligar para o ramal, passando o número discado
        &dial_e_grava(${EXTEN}, "suporte");
        
        // Checa se a chamada foi atendida
        if (${DIALSTATUS} != "ANSWER") {
            Playback(usuario-nao-disponivel);
        }
        
        Hangup();
    }
}
```

### Tratamento de Exceções em Macros com `catch`

O bloco `catch` em uma macro permite que você defina extensões especiais
(como \`h\`, \`i\`, \`t\`) que serão executadas caso o evento ocorra
durante a macro. Esta é uma funcionalidade avançada que oferece um
controle mais robusto sobre o fluxo. A documentação oficial do AEL2
detalha que a sintaxe para o \`catch\` é similar à de um contexto e pode
ser usada para tratar eventos como um usuário pressionar a tecla do
operador (\`o\`) ou o hangup da chamada (\`h\`) durante uma macro.

``` ael
macro std-exten(ext, dev) {
    Dial(${dev}/${ext}, 20);
    switch(${DIALSTATUS}) {
    case BUSY:
        Voicemail(b${ext});
        break;
    default:
        Voicemail(u${ext});
    }

    // O bloco 'catch' é executado se houver um evento 'a' (assistente)
    catch a {
        VoiceMailMain(${ext});
        return;
    }
}
```

## 4.2 - Funções

As funções são usadas para manipular ou obter valores, e podem ser
chamadas como parte de uma expressão. Ao contrário das macros, elas
**retornam um valor**.

### Funções Built-in (Integradas)

O Asterisk oferece uma vasta biblioteca de funções internas que podem
ser usadas em qualquer lugar do seu dialplan.

- **`LEN()`**: Retorna o tamanho de uma string. Ex: `${LEN(${EXTEN})}`.
- **`STRFTIME()`**: Formata data e hora. Ex:
  `${STRFTIME(${EPOCH},,%Y-%m-%d)}`.
- **`GROUP()`**: Gerencia grupos de canais. Ex: `${GROUP_COUNT(sales)}`.
- **`MATH()`**: Realiza operações matemáticas. Ex: `${MATH(5 + 3)}`.
- **`ODBC_...`**: Funções para interagir com bancos de dados.

**Atenção**: Diferente de algumas linguagens, a concatenação de strings
no Asterisk é feita simplesmente colocando as variáveis lado a lado. O
`CONCAT()` não existe.

``` ael
// Concatenação de strings
Set(NOME_COMPLETO="${PRIMEIRO_NOME} ${SOBRENOME}"); 
```

## 4.3 - Comparando Macros e Funções

| Característica | Macros | Funções |
|----|----|----|
| **Retorno** | Não retornam valor. | Retornam um valor. |
| **Uso** | Executam uma sequência de aplicações. | Usadas em expressões para obter um valor. |
| **Sintaxe** | Chamadas com `exec` ou \`&\`nome_da_macro(params). | Chamadas com `${FUNCAO(params)}`. |
| **Exemplo** | `&DialAndMonitor(100);` | `Set(DURACAO=${LEN(${CALLERID(num)})});` |

## 4.4 - Modularizando com `include`

A melhor prática para projetos grandes é criar uma hierarquia de
arquivos e usar o comando `include` para organizá-los. A documentação do
AEL2 menciona a capacidade de usar a diretiva `#include` com "globbing"
(coringas). Isso permite incluir múltiplos arquivos com uma única linha,
facilitando a gestão de projetos grandes e complexos.

Exemplo de estrutura de projeto:

``` text
/etc/asterisk/
├── extensions.ael
├── dialplan/
│   ├── globals.ael
│   ├── entradas.ael
│   ├── ramais.ael
│   └── servicos.ael
```

E o arquivo principal `extensions.ael` inclui os demais:

``` ael
// Arquivo: extensions.ael

// Inclui arquivos de dialplan de subdiretórios com wildcards
#include "dialplan/*.ael";

context default {
    include entradas-principais;
}
```

[Voltar para o Índice](index.html)
