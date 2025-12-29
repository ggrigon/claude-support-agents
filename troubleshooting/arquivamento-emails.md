# Arquivamento de Contas de Email

Procedimento para arquivar contas de email antes de removê-las do servidor.

## Quando usar

Cliente deseja:
- Remover contas de email que não são mais usadas
- Manter backup dos dados para consulta futura
- Liberar espaço no servidor
- Reduzir plano de hospedagem

## Limitação do cPanel

O cPanel **não possui recurso nativo** para arquivar contas de email em arquivo único portável (como .PST do Outlook).

## Procedimento manual

### 1. Localizar a pasta da conta

Caminho no servidor:
```
/home/USUARIO_CPANEL/mail/DOMINIO/CONTA/
```

Exemplo:
```
/home/cliente/mail/dominio.com.br/comercial/
```

### 2. Compactar via Gerenciador de Arquivos (cPanel)

1. Acessar cPanel > Gerenciador de Arquivos
2. Navegar até `mail/DOMINIO/`
3. Selecionar a pasta da conta (ex: `comercial`)
4. Clicar em **Compactar**
5. Escolher formato ZIP
6. Nomear o arquivo (ex: `comercial_backup_2024.zip`)

### 3. Download do arquivo

1. Após compactação, clicar com botão direito no arquivo .zip
2. Selecionar **Download**
3. Salvar em local seguro (HD externo, NAS, nuvem)

### 4. Remover a conta

Após confirmar que o backup foi baixado:
1. cPanel > Contas de Email
2. Localizar a conta
3. Clicar em **Gerenciar** > **Excluir**

## Restauração futura

Se precisar consultar os emails arquivados:

### Opção 1: Restaurar no servidor
1. Recriar a conta com o mesmo endereço
2. Fazer upload do arquivo .zip via Gerenciador de Arquivos
3. Descompactar no caminho `mail/DOMINIO/CONTA/`
4. Acessar via Webmail

### Opção 2: Consulta local
1. Descompactar o arquivo .zip no computador
2. Os emails estão em formato Maildir (arquivos de texto)
3. Podem ser importados em clientes como Thunderbird

## Modelo de resposta ao cliente

### Oferecendo o serviço

```
No cPanel, não há um recurso nativo para arquivar contas de email
em arquivo único portável (como .PST). Mas é possível fazer isso
de forma manual:

1. Compactamos a pasta da conta de email no servidor
2. Você faz o download do arquivo .zip
3. Removemos a conta do cPanel

Se precisar no futuro, basta recriar a conta e restaurar o conteúdo.

Se quiser, é só passar a lista das contas que pretende arquivar.
A gente organiza os arquivos compactados para download.
```

### Após solicitação do cliente

```
Solicitação recebida. Estamos providenciando o arquivamento das contas:

- conta1@dominio.com.br
- conta2@dominio.com.br

Retornamos com o link para download assim que estiver pronto.
```

## Dicas

- **Antes de excluir**: Sempre confirmar que cliente baixou o arquivo
- **Nomenclatura**: Usar padrão `conta_backup_AAAA-MM.zip` para fácil identificação
- **Contas grandes**: Avisar que download pode demorar dependendo do tamanho
- **Redução de plano**: Após limpeza, cliente pode solicitar downgrade
