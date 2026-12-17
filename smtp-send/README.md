# smtp-send

CLI simples para enviar e-mails por SMTP. A configuração do servidor fica num `.env` ao lado do script; destinatários, assunto, corpo e anexos vêm pela linha de comando.

Só usa a biblioteca padrão do Python 3 (testado com 3.12). Não precisa instalar nada.

## Configuração

Copie o modelo e preencha:

```bash
cd smtp-send
cp .env.example .env
chmod 600 .env
```

O `.env` é ignorado pelo git (veja o `.gitignore` da raiz).

| Variável | Obrigatória | Padrão | Descrição |
| --- | --- | --- | --- |
| `SMTP_HOST` | sim | | Servidor SMTP, ex.: `smtp.gmail.com` |
| `SMTP_PORT` | não | `587` | Porta do servidor |
| `SMTP_SECURITY` | não | `starttls` | `starttls` (porta 587), `ssl` (porta 465) ou `none` (sem criptografia, só para testes locais) |
| `SMTP_USER` | não | | Usuário para login. Se vazio, não faz login |
| `SMTP_PASSWORD` | não | | Senha do usuário |
| `SMTP_FROM` | não* | `SMTP_USER` | Endereço do remetente. *Obrigatório se `SMTP_USER` estiver vazio |
| `SMTP_FROM_NAME` | não | | Nome exibido do remetente |

Regras do arquivo: uma variável por linha no formato `CHAVE=valor`; linhas vazias e começadas com `#` são ignoradas; aspas simples ou duplas em volta do valor são removidas; `export ` no início é aceito.

Variáveis já definidas no ambiente têm prioridade sobre o `.env`, então dá para sobrescrever pontualmente:

```bash
SMTP_FROM=outro@dominio.com ./smtp-send --to x@y.com -s "Oi" -b "teste"
```

Para usar outro arquivo de configuração: `--env ~/.config/smtp-trabalho.env`.

### Exemplos de servidores

Gmail (exige verificação em duas etapas e uma [senha de app](https://myaccount.google.com/apppasswords), não a senha da conta):

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURITY=starttls
SMTP_USER=voce@gmail.com
SMTP_PASSWORD=abcdefghijklmnop
```

Mesmo servidor via SSL direto:

```env
SMTP_PORT=465
SMTP_SECURITY=ssl
```

Outlook/Office 365: `SMTP_HOST=smtp.office365.com`, porta `587`, `starttls`.

## Uso

```
smtp-send --to DEST [--to DEST ...] -s ASSUNTO [-b TEXTO | -f ARQUIVO]
          [--cc END] [--bcc END] [--html] [-a ANEXO ...] [--reply-to END]
          [--env CAMINHO] [--dry-run]
```

| Parâmetro | Descrição |
| --- | --- |
| `--to` | Destinatário. Obrigatório. Repita a opção ou separe por vírgula |
| `--cc` | Cópia. Repetível ou separado por vírgula |
| `--bcc` | Cópia oculta (não aparece nos cabeçalhos). Repetível ou separado por vírgula |
| `-s`, `--subject` | Assunto. Obrigatório |
| `-b`, `--body` | Corpo da mensagem como texto |
| `-f`, `--body-file` | Lê o corpo de um arquivo (UTF-8) |
| `--html` | Envia o corpo como HTML (com uma alternativa em texto simples) |
| `-a`, `--attach` | Anexa um arquivo. Repita para vários. O tipo MIME é deduzido pela extensão |
| `--reply-to` | Endereço para respostas |
| `--env` | Caminho de outro `.env` (padrão: o `.env` da pasta do script) |
| `--dry-run` | Mostra a mensagem montada e não envia |

Se nem `--body` nem `--body-file` forem passados, o corpo é lido da entrada padrão quando ela vem de um pipe; caso contrário a mensagem vai com corpo vazio.

### Exemplos

```bash
./smtp-send --to fulano@exemplo.com -s "Olá" -b "Mensagem de teste"

./smtp-send --to a@x.com,b@y.com --cc chefe@x.com -s "Relatório" -f relatorio.txt -a relatorio.pdf -a dados.csv

./smtp-send --to fulano@exemplo.com -s "Newsletter" --html -f email.html

df -h | ./smtp-send --to eu@exemplo.com -s "Espaço em disco"

./smtp-send --to fulano@exemplo.com -s "Teste" -b "oi" --dry-run
```

Para chamar de qualquer lugar, crie um link num diretório do `PATH`:

```bash
ln -s "$PWD/smtp-send" ~/.local/bin/smtp-send
```

O `.env` continua sendo procurado na pasta real do script, mesmo chamado pelo link.

## Saída e códigos de retorno

- `0`: enviado (imprime `Enviado para ...`) ou `--dry-run` concluído.
- `1`: erro de configuração, arquivo de corpo/anexo inexistente, autenticação recusada, erro SMTP ou falha de conexão. A mensagem vai para o stderr, começando com `erro`.
- `2`: parâmetros inválidos (erro do `argparse`).

## Testando sem enviar de verdade

Além do `--dry-run`, dá para subir um servidor SMTP local que só imprime as mensagens recebidas (precisa do pacote `aiosmtpd`):

```bash
python3 -m aiosmtpd -n -l localhost:1025
```

E usar um `.env` de teste:

```env
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_SECURITY=none
SMTP_FROM=teste@localhost
```
