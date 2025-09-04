# Capítulo 5: Aplicações e Funções Avançadas

------------------------------------------------------------------------

Esta seção aprofunda o uso de aplicações e funções para criar sistemas
de telefonia mais complexos e inteligentes.

## 5.1 - Aplicações Essenciais

Embora já tenhamos visto aplicações como `Dial()` e `Playback()`,
existem outras aplicações fundamentais para um dialplan avançado:

- **`Set()`**: A aplicação mais básica, essencial para a lógica do
  *dialplan*.
- **`CHANNEL(channelvar)`**: Permite inspecionar e modificar variáveis
  do canal. Ex: `Set(CHANNEL(language)=pt_BR);`.
- **`GoSub()`**: Similar ao `Goto`, mas com a capacidade de retornar ao
  ponto de partida. Ideal para sub-rotinas e para evitar a repetição de
  código.
- **`Voicemail()`**: Envia a chamada para a caixa postal. Ex:
  `Voicemail(default, 101);`.

Exemplo de uso de `GoSub()`:

``` ael
// Sub-rotina para saudação
context subrotinas {
    [saudar-chamador]
    s => {
        Answer();
        Playback(bem-vindo);
        Return();
    }
}

context principal {
    100 => {
        GoSub(subrotinas, saudar-chamador, 1);
        Verbose(1, "Retornou da subrotina de saudacao.");
        Dial(PJSIP/101);
        Hangup();
    }
}
```

## 5.2 - Interação com Bancos de Dados: \`ODBC\` e \`Realtime\`

AEL, por si só, não interage diretamente com SQL. No entanto, o Asterisk
oferece funções poderosas para se conectar a bancos de dados. A
abordagem mais tradicional é via ODBC, mas a funcionalidade de
"Realtime" oferece uma integração mais robusta e dinâmica.

#### Integração via ODBC (Open Database Connectivity)

A função `ODBC_SQL()` permite executar consultas SQL e armazenar o
resultado em uma variável do dialplan. Para que o Asterisk se conecte ao
seu banco de dados, você deve:

1.  Instale os pacotes necessários: `unixodbc`, `unixodbc-dev`, e o
    driver do seu banco de dados (ex: `libmyodbc`).
2.  Configure o arquivo `/etc/odbc.ini` com as informações do seu banco
    de dados.
3.  Configure o arquivo `/etc/asterisk/res_odbc.conf` para que o
    Asterisk saiba qual fonte de dados usar.

**Exemplo de consulta SQL para obter o ramal de um usuário:**

``` ael
// Esta função consulta o banco de dados 'asterisk' para o ramal associado ao Caller ID
context consulta-banco {
    _X. => {
        Answer();
        
        // Executa uma consulta SQL e armazena o resultado em RAMAL_DESTINO
        Set(RAMAL_DESTINO=${ODBC_SQL(asterisk, SELECT ramal FROM usuarios WHERE telefone = '${CALLERID(num)}' LIMIT 1)});
        
        if (${ISNULL(${RAMAL_DESTINO})}) {
            Verbose(1, "Numero de telefone nao encontrado no banco de dados.");
            Playback(usuario-nao-cadastrado);
        } else {
            Verbose(1, "Chamada para o ramal: ${RAMAL_DESTINO}");
            Dial(PJSIP/${RAMAL_DESTINO}, 30);
        }
        
        Hangup();
    }
}
```

#### Integração via \`Realtime\`

As funções \`Realtime()\` e \`RealtimeUpdate()\` são mais avançadas e
permitem um gerenciamento de dados mais dinâmico. Elas são ideais para
PABXs que precisam de configurações de endpoints, planos de discagem e
outros parâmetros que podem mudar frequentemente e que são armazenados
em um banco de dados. A documentação do Asterisk mostra o uso de
\`Realtime()\` para consultar e o \`RealtimeUpdate()\` para alterar
valores, permitindo uma gestão completa do dialplan via banco de dados.

## 5.3 - Execução de Comandos do Sistema com \`System()\`

A aplicação `System()` permite que o dialplan execute comandos do
sistema operacional, como scripts ou utilitários externos. Isso é
extremamente poderoso, mas deve ser usado com cautela, pois pode
apresentar riscos de segurança. É uma ferramenta útil para automação de
tarefas, como enviar dados para um arquivo de log customizado, iniciar
um script de backup ou interagir com outros serviços.

**Exemplo de uso da aplicação \`System()\`:**

``` ael
context comandos-sistema {
    _s => {
        Answer();
        Verbose(1, "Executando um script externo...");
        // Executa um script de shell que pode, por exemplo, registrar um evento em outro lugar
        System(/usr/local/bin/log_evento.sh "Chamada iniciada por ${CALLERID(num)}");
        Playback(pronto);
        Hangup();
    }
}
```

## Conclusão

Neste capítulo, você viu como o AEL vai além das funções básicas do
dialplan, permitindo a integração com serviços externos. Ao dominar o
uso de bancos de dados via ODBC e Realtime, e a execução de comandos do
sistema, você tem as ferramentas para criar soluções de telefonia
extremamente robustas, flexíveis e dinâmicas.

No próximo capítulo, vamos focar em como gerenciar um dos recursos mais
importantes para um Call Center: as filas de atendimento.

[Voltar para o Índice](index.html)
