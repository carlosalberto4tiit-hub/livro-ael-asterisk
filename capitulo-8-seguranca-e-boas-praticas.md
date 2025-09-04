# Capítulo 8: Segurança e Boas Práticas

------------------------------------------------------------------------

A segurança é um aspecto crítico de qualquer sistema de comunicação. Um
*dialplan* AEL mal configurado pode abrir a porta para fraudes, ataques
de negação de serviço e o uso não autorizado da sua infraestrutura. O
AEL, com sua lógica de controle, é uma das melhores ferramentas para
mitigar esses riscos diretamente no *dialplan*.

## 8.1 - Entendendo os Riscos e a Mitigação

As duas principais vulnerabilidades no Asterisk são o acesso não
autorizado por meio da Internet (PJSIP) e a discagem não autorizada por
canais internos.

**Mitigação com Fail2Ban:**

A forma mais eficaz de combater isso é com o **Fail2Ban**. Ele monitora
os logs do Asterisk e, se detectar múltiplas tentativas de autenticação
falhas de um mesmo IP, bane esse IP temporariamente usando o firewall do
sistema.

**Configuração do Fail2Ban para Asterisk:**

1.  **Instale o Fail2Ban:** `sudo apt-get install fail2ban`.
2.  **Crie ou edite o arquivo `/etc/fail2ban/jail.local`** e adicione as
    seguintes linhas:

``` ini
[asterisk]
enabled = true
filter = asterisk
action = iptables-allports[name=ASTERISK, protocol=all]
logpath = /var/log/asterisk/full
bantime = 3600  ; Tempo de ban em segundos (1 hora)
maxretry = 5    ; Número de tentativas antes do banimento
```

3.  **Certifique-se de que a configuração do Asterisk está gerando logs
    para o `fail2ban`:** No arquivo `/etc/asterisk/logger.conf`, garanta
    que a linha `full` contém a opção `security`.

``` ini
[general]
; Outras configurações de log...

[logfiles]
; Registra mensagens de segurança no log 'full'
full => notice,warning,error,verbose,dtmf,fax,security
```

4.  **Reinicie os serviços:** `sudo systemctl restart asterisk` e
    `sudo systemctl restart fail2ban`.

## 8.2 - Implementando Segurança com o AEL

O *dialplan* em AEL pode agir como uma camada de segurança adicional,
complementando as regras de firewall e as configurações de endpoints.

#### Restringindo Acesso por Contexto

A maneira mais fundamental de segurança é garantir que o seu `contexto`
para canais externos (`trunk`s) **não** inclua o contexto dos seus
ramais internos.

``` ael
// extensions.ael
context from-trunk {
    // Apenas permite discagem para o IVR ou ramais específicos (se necessário)
    _X. => {
        // Roteamento de chamadas externas
        Goto(menu-principal, s, 1);
    }
}

context ramais-internos {
    // Somente permite chamadas internas e externas autorizadas
    _1XX => {
        Dial(PJSIP/${EXTEN});
    }
    _0. => {
        // Rota para a operadora, mas com validação de ramal de origem
        Dial(PJSIP/${EXTEN}@trunk-operadora);
    }
}
```

#### Usando Listas Negras com `BLACKLIST()`

A função `BLACKLIST()` permite verificar se um número de telefone está
em uma lista negra.

**Exemplo:**

``` ael
context blacklist-check {
    _X. => {
        if (${BLACKLIST()}) {
            Verbose(1, "Chamada do numero ${CALLERID(num)} na lista negra. Desligando.");
            Playback(numero-na-lista-negra);
            Hangup();
        } else {
            // Se o numero nao estiver na lista, roteia normalmente
            Goto(contexto-principal, s, 1);
        }
    }
}
```

Para adicionar números à lista negra, use o comando `database put` no
CLI: `*CLI> database put blacklist 5511987654321 1`.

## 8.3 - Anti-padrões e Boas Práticas de Design de Dialplan

O design de um dialplan deve priorizar a experiência do usuário e a
manutenibilidade. Os anti-padrões mais comuns são:

- **Uso de Playback() em menus interativos**: A aplicação Playback()
  toca todo o áudio de uma vez, impedindo que o usuário digite uma opção
  a qualquer momento. A melhor prática é usar a aplicação
  `Background()`, que toca o áudio e, ao mesmo tempo, escuta a entrada
  DTMF do usuário.
- **Menus longos e aninhados**: Um design com muitas opções ou múltiplos
  níveis de menus dificulta a memorização para o usuário e torna o
  dialplan complexo e difícil de manter. A solução é simplificar o menu
  e usar atalhos sempre que possível.
- **Redirecionamento para o início**: Direcionar o usuário para o início
  do menu após um erro ou timeout (com `goto telemarket|s|begin`, por
  exemplo) é frustrante. A melhor prática é tratar o erro no contexto,
  oferecendo a opção de repetição do menu atual.

## 8.4 - Boas Práticas de Codificação para Segurança

- **Validação de Entrada:** Sempre valide os dados que chegam de fontes
  externas, como o `Caller ID` ou dígitos discados por um usuário. Use
  `LEN()` e padrões de discagem (`_X.`) para garantir que os números
  tenham o formato correto.
- **Permissões de Arquivos:** Certifique-se de que os arquivos `.ael` e
  `.conf` têm permissões de leitura apenas para o usuário do Asterisk.
- **Senhas Fortes:** Implemente senhas fortes para ramais e use chaves
  (keys) quando possível. O *dialplan* não tem controle total sobre
  isso, mas é uma prática essencial.
- **Comentários:** Documente suas regras de segurança. Explique por que
  um determinado contexto tem restrições ou por que uma variável é
  validada.

[Voltar para o Índice](index.html)
