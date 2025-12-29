# Claude Support Agents

Este repositório contém agentes especializados para auxiliar no atendimento de suporte técnico de hospedagem cPanel/WHM.

## Fontes de consulta

- **Wiki interna**: `wiki/` (se existir - base de conhecimento da equipe)
- **cPanel Docs**: https://docs.cpanel.net
- **WHM Docs**: https://docs.cpanel.net/whm/
- **Let's Encrypt**: https://letsencrypt.org/docs/
- **WordPress Codex**: https://developer.wordpress.org/

> **Importante**: Se existir a pasta `wiki/`, sempre consultá-la antes de responder. Ela contém casos reais e soluções já validadas pela equipe.

## Alertas importantes

### Cliente nervoso ou solicitações fora do contrato

Quando identificar:
- Cliente visivelmente irritado ou frustrado
- Solicitações que parecem fora do escopo do serviço
- Ameaças de cancelamento ou reclamações públicas
- Pedidos de compensação ou reembolso

**SEMPRE:**
1. Alertar o atendente sobre a situação delicada
2. Sugerir tom mais empático e acolhedor
3. Indicar se a solicitação está ou não prevista em contrato (se houver referência)
4. Oferecer alternativas quando possível

**Ver também:** `templates/situacoes-delicadas.md`

## Agentes disponíveis

| Agente | Uso |
|--------|-----|
| `@agent-cpanel-email` | Problemas com email (SMTP, POP3, IMAP, webmail, SPF/DKIM) |
| `@agent-cpanel-dns` | Configuração de DNS, zonas, propagação |
| `@agent-cpanel-hosting` | Hospedagem, PHP, banco de dados, FTP, .htaccess |
| `@agent-cpanel-ssl` | Certificados SSL/TLS, Let's Encrypt |
| `@agent-cpanel-backup` | Backups, restauração, JetBackup |
| `@agent-cpanel-security` | Malware, invasões, Imunify360, bloqueios |
| `@agent-wordpress` | WordPress, plugins, erros, otimização |
| `@agent-dominio` | Registro, transferência, renovação de domínios |
| `@agent-migracao` | Migração de sites e contas |
| `@agent-infra` | Infraestrutura, servidores, WHM |
| `@agent-billing` | Financeiro, cobranças, renovações |

## Estrutura do repositório

```
claude-support-agents/
├── .claude/
│   └── agents/             # Agentes especializados
├── wiki/                   # (Opcional) Base de conhecimento interna
├── templates/              # Templates de respostas
├── troubleshooting/        # Erros comuns e soluções
└── CLAUDE.md               # Este arquivo
```

## Diretrizes gerais

1. **Tom de voz**: Profissional, mas caloroso e acessível
2. **Linguagem**: Português brasileiro, evitar jargões técnicos desnecessários
3. **Estrutura**: Respostas organizadas com bullet points e negrito para destaques
4. **Proatividade**: Sempre oferecer próximos passos claros
5. **Empatia**: Reconhecer a frustração do cliente antes de partir para a solução

## Evolução

Este repositório evolui conforme novos cenários de suporte são identificados. Contribua adicionando:
- Novos erros comuns em `troubleshooting/`
- Melhorias nos prompts dos agentes
- Novos templates de resposta
