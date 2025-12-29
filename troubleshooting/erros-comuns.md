# Erros Comuns e Soluções

## Erros HTTP

### 500 Internal Server Error
**Causas:**
- Erro de sintaxe em PHP
- .htaccess mal configurado
- Permissões incorretas
- Limite de memória PHP

**Diagnóstico:**
```bash
tail -f ~/logs/error.log
```

**Soluções:**
1. Renomear .htaccess temporariamente
2. Verificar permissões (644 arquivos, 755 pastas)
3. Aumentar memory_limit no php.ini
4. Verificar logs de erro

---

### 502 Bad Gateway
**Causas:**
- PHP não respondendo
- Timeout de execução
- Servidor sobrecarregado

**Soluções:**
1. Verificar se PHP está rodando
2. Aumentar max_execution_time
3. Verificar recursos do servidor

---

### 503 Service Unavailable
**Causas:**
- Servidor em manutenção
- Sobrecarga de recursos
- Limite de processos atingido

**Soluções:**
1. Verificar status do servidor
2. Identificar processos pesados
3. Escalar para N2 se necessário

---

### 403 Forbidden
**Causas:**
- Permissões incorretas
- Bloqueio por ModSecurity
- Sem index file
- IP bloqueado

**Soluções:**
1. Verificar permissões
2. Verificar logs do ModSecurity
3. Criar arquivo index
4. Verificar bloqueios de firewall

---

### 404 Not Found
**Causas:**
- Arquivo não existe
- URL incorreta
- Rewrite rules quebradas

**Soluções:**
1. Verificar se arquivo existe
2. Verificar .htaccess
3. Verificar permalinks (WordPress)

---

## Erros de Email

### Bloqueio de IP na Microsoft (Outlook/Hotmail/Live)

**Erro típico:**
```
550 5.7.1 Unfortunately, messages from [IP] weren't sent.
Please contact your Internet service provider since part of
their network is on our block list (S3150).
```

**Causa:**
- IP do servidor em blacklist da Microsoft
- Geralmente por alto volume de envios ou comportamento de spam de outro cliente no servidor compartilhado

**Procedimento:**
1. Acessar https://sender.office.com/
2. Preencher formulário de desbloqueio com o IP
3. Anotar número do protocolo (Case Number) em nota interna
4. Prazo: 24-48h para liberação
5. Se não resolver, responder ao email automático da Microsoft para escalar a atendente humano

**Orientação preventiva ao cliente:**
- Envios em massa (promoções, cartões, newsletters) devem usar ferramentas de email marketing (Mailchimp, RD Station, etc.)
- Servidor de hospedagem compartilhada não é indicado para envios em volume
- Esse tipo de envio prejudica a reputação do IP e afeta todos os clientes do servidor

---

### "Login invalid" / "Authentication failed"
**Causas:**
- Senha incorreta
- Conta não existe
- Conta suspensa

**Soluções:**
1. Verificar se conta existe no cPanel
2. Resetar senha
3. Verificar se não está suspensa

---

### "Mailbox full"
**Causas:**
- Cota de email atingida

**Soluções:**
1. Limpar emails antigos
2. Aumentar cota no cPanel

---

### "Connection refused"
**Causas:**
- Porta bloqueada
- Servidor incorreto
- Firewall

**Soluções:**
1. Verificar configurações de porta
2. Testar portas alternativas
3. Verificar firewall local

---

## Erros de WordPress

### Tela branca (WSOD)
**Diagnóstico:**
```php
// wp-config.php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
```

**Soluções:**
1. Verificar debug.log
2. Desativar plugins via FTP (renomear pasta)
3. Ativar tema padrão
4. Aumentar memory_limit

---

### "Error establishing database connection"
**Causas:**
- Credenciais incorretas no wp-config.php
- MySQL parado
- Banco corrompido

**Soluções:**
1. Verificar dados em wp-config.php
2. Verificar se MySQL está rodando
3. Reparar banco: `wp db repair`

---

## Erros de SSL

### "Certificate not trusted"
**Causas:**
- Certificado autoassinado
- Certificado expirado
- Chain incompleta

**Soluções:**
1. Emitir Let's Encrypt via cPanel
2. Verificar data de expiração
3. Reinstalar certificado

---

### "Mixed content"
**Causas:**
- Recursos HTTP em página HTTPS

**Soluções:**
1. Identificar recursos com problema (F12 > Console)
2. Atualizar URLs no banco (search-replace)
3. Forçar HTTPS no .htaccess
