# Capítulo 7: Debugging e Solução de Problemas

------------------------------------------------------------------------

Escrever um *dialplan* AEL é apenas metade do trabalho; a outra metade é
garantir que ele funcione como esperado e saber como solucionar
problemas quando algo der errado. O Asterisk oferece uma série de
ferramentas poderosas para isso.

## 7.1 - A Interface de Linha de Comando (CLI)

O `Asterisk CLI` (Command Line Interface) é a sua melhor ferramenta de
depuração. Para acessá-lo, execute:

``` bash
sudo asterisk -rvvv
```

O `v` significa "verbose" (detalhado). Quanto mais `v`s você usar, mais
informações de depuração serão exibidas no console.

#### Comandos Essenciais para Depuração

Além dos comandos de inspeção do dialplan, a documentação oficial do
AEL2 detalha uma série de comandos específicos para depurar arquivos
AEL:

- **`ael reload`**: Recarrega o arquivo `extensions.ael` no CLI.
- **`ael debug contexts`**: Ativa a depuração de contextos AEL no CLI.
- **`ael debug macros`**: Ativa a depuração de macros AEL no CLI.
- **`ael debug read`**: Ativa a depuração de leitura (read) AEL no CLI.
- **`ael debug tokens`**: Ativa a depuração de tokens AEL no CLI.
- **`ael no debug`**: Desativa as mensagens de depuração AEL no CLI.
- **`dialplan show <contexto>`**: Mostra o *dialplan* compilado para um
  contexto específico. É vital para verificar se o seu arquivo AEL foi
  carregado corretamente e se as prioridades e a sintaxe estão como você
  esperava.

**Exemplo:**

``` bash
*CLI> dialplan show ivr-principal
[ Context 'ivr-principal' created by 'pbx_ael' ]
  's' =>      1. Answer()                            [pbx_ael]
              2. Gosub(globals,s,1)                  [pbx_ael]
              3. AGI(check_holiday.agi)              [pbx_ael]
              4. Set(DIA_SEMANA=${STRFTIME(${EPOCH},,%w)}) [pbx_ael]
              ...
```

Se você notar que uma extensão ou um comando está faltando ou em uma
prioridade incorreta, há um problema de sintaxe no seu AEL.

- **`core show channels verbose`**: Exibe informações detalhadas sobre
  todos os canais ativos no Asterisk, incluindo o contexto, a extensão,
  o estado atual e as variáveis de canal.

**Exemplo:**

``` bash
*CLI> core show channels verbose
Channel              Context        Extension      Prio State   Application  Data
PJSIP/101-00000001   ramais         s              1    Up      Answer       (N/A)
```

- **`pjsip show endpoints`**: Útil para verificar se os seus ramais
  (endpoints) estão registrados e acessíveis.
- **`logger reload`**: Se você estiver modificando os logs, este comando
  recarrega a configuração.

### 7.2 - Ferramenta \`aelparse\` e Checagens Semânticas

Além de depurar no CLI, o Asterisk oferece a ferramenta \`aelparse\`
para verificar a sintaxe e a semântica do seu arquivo \`extensions.ael\`
antes de recarregá-lo. Esta é uma etapa crucial para evitar erros e
compilações problemáticas.

#### Uso da Ferramenta \`aelparse\`

O \`aelparse\` é um executável de linha de comando que pode ser
encontrado no diretório \`utils/\` da sua instalação do Asterisk. Suas
opções principais são:

- **\`aelparse -w\`**: Converte o arquivo AEL para o formato
  \`extensions.conf\` e o salva como \`extensions.conf.aeldump\`. Isso é
  útil para verificar exatamente como o AEL compila sua lógica.
- **\`aelparse -q\`**: Executa o analisador e mostra apenas avisos e
  erros, suprimindo as mensagens de progresso.
- **\`aelparse -d\`**: Faz com que o \`aelparse\` procure o arquivo
  \`extensions.ael\` no diretório atual, em vez do diretório de
  configuração padrão do Asterisk (\`/etc/asterisk\`).

#### Checagens de Compilação (Semantic Checks)

Durante a compilação, o AEL2 realiza uma série de verificações para
garantir a consistência e a validade do seu dialplan. As mais
importantes são:

- \*\*Validação de Parâmetros\*\*: Verifica se os argumentos passados
  para uma aplicação estão corretos e se todos os argumentos
  obrigatórios estão presentes.
- \*\*Conflitos de \`case\`\*\*: Avisa se um \`switch\` usa uma variável
  que não cobre todos os valores possíveis. Adicionar um \`default\`
  resolve este problema.
- \*\*\`goto\` e \`jump\`\*\*: Garante que o label de destino de um
  \`goto\` ou \`jump\` exista no contexto especificado, evitando erros
  em tempo de execução.
- \*\*Validação de Labels\*\*: Emite um aviso se um label é um valor
  numérico, o que pode causar conflito com as prioridades internas do
  Asterisk.

## 7.3 - Usando a Aplicação `Verbose()` para Rastreamento

A aplicação `Verbose()` é a sua ferramenta de rastreamento mais básica.
Ela escreve mensagens personalizadas no console do Asterisk, permitindo
que você siga o fluxo da chamada.

**Sintaxe:**

``` ael
Verbose(nível, "Mensagem de log aqui");
```

O `nível` de verbosidade define se a mensagem será exibida ou não. A
mensagem só aparecerá no CLI se o seu nível de verbosidade atual for
igual ou superior ao nível especificado no comando.

**Exemplo prático de rastreamento:**

``` ael
context rastreamento-exemplo {
    _X. => {
        Answer();
        
        Verbose(3, "Iniciando a chamada para o numero: ${EXTEN}");
        
        Set(STATUS_ATUAL="Tentando conexao");
        Verbose(2, "Variavel STATUS_ATUAL: ${STATUS_ATUAL}");
        
        Dial(PJSIP/${EXTEN}, 20);
        
        if (${DIALSTATUS} == "ANSWER") {
            Verbose(1, "A chamada foi atendida com sucesso.");
        } else {
            Verbose(1, "A chamada nao foi atendida. Status: ${DIALSTATUS}");
        }
        
        Hangup();
    }
}
```

Ao executar `sudo asterisk -rvvvv`, você verá as mensagens de todos os
níveis de `Verbose()`, ajudando a entender exatamente onde a chamada
falhou.

## 7.4 - Ferramentas de Log e Tracing

Além do CLI, o Asterisk armazena logs detalhados em
`/var/log/asterisk/full`. Este arquivo é um recurso valioso para
analisar problemas que ocorreram no passado.

- **`tail -f /var/log/asterisk/full`**: Use este comando para seguir o
  log em tempo real. É útil para ver o que está acontecendo sem precisar
  estar logado no CLI do Asterisk.
- **Log de Erros:** O log detalhado mostrará avisos (`WARNINGs`), erros
  (`ERRORs`) e informações de depuração, o que pode ajudar a identificar
  problemas de sintaxe ou de lógica.

[Voltar para o Índice](index.html)
