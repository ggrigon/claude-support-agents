# Claude Support Agents

Sistema de agentes especializados para auxiliar no atendimento de suporte técnico de hospedagem cPanel/WHM, usando Claude Code.

## O que é isso?

Uma coleção de agentes e templates para ajudar equipes de suporte técnico a responder tickets de forma mais rápida e consistente, utilizando o [Claude Code](https://claude.com/claude-code) da Anthropic.

## Funcionalidades

- **Agentes especializados** por área (email, DNS, SSL, WordPress, etc.)
- **Templates de resposta** para situações comuns
- **Guias de troubleshooting** para erros frequentes
- **Tom de voz** consistente e profissional

## Estrutura

```
claude-support-agents/
├── .claude/
│   └── agents/             # Agentes especializados por área
├── wiki/                   # (Opcional) Base de conhecimento interna
├── templates/              # Templates de respostas
├── troubleshooting/        # Erros comuns e soluções
└── CLAUDE.md               # Instruções para o Claude
```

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
| `@suporte` | Agente unificado para casos gerais |

## Como usar

1. Clone este repositório
2. Abra com Claude Code: `claude-code .`
3. Invoque um agente: `@agent-cpanel-email`
4. Cole o ticket do cliente e peça ajuda

### Exemplo

```
@agent-cpanel-email

Cliente reporta:
"Não consigo enviar emails para @hotmail.com, retorna erro"

Ajuda a formular uma resposta?
```

## Wiki interna (recomendado)

Para melhores resultados, crie uma pasta `wiki/` com sua base de conhecimento interna:

- Procedimentos específicos da sua empresa
- Casos resolvidos anteriormente
- IPs de servidores, configurações padrão
- Links para sistemas internos

O Claude vai consultar essa base antes de responder, tornando as respostas muito mais precisas e alinhadas com seus processos.

**Estrutura sugerida:**
```
wiki/
├── page/
│   ├── email.txt           # Índice de problemas de email
│   ├── dns.txt              # Procedimentos de DNS
│   └── casos-resolvidos/    # Histórico de soluções
├── infra.txt                # Dados de infraestrutura
└── procedimentos.txt        # SOPs da equipe
```

## Personalização

1. **CLAUDE.md**: Ajuste o tom de voz, links de documentação e contratos
2. **Agentes**: Adicione configurações específicas (portas, servidores, etc.)
3. **Templates**: Crie templates para situações recorrentes na sua operação
4. **Troubleshooting**: Adicione erros específicos que sua equipe encontra

## Diretrizes de tom de voz

- **Profissional, mas caloroso**: Evitar frieza corporativa
- **Didático**: Explicar o "porquê", não só o "como"
- **Proativo**: Sempre oferecer próximos passos
- **Empático**: Reconhecer a frustração antes de partir para a solução

## Contribuindo

Contribuições são bem-vindas! Você pode:
- Adicionar novos erros em `troubleshooting/`
- Melhorar os prompts dos agentes
- Criar novos templates de resposta
- Traduzir para outros idiomas

## Licença

MIT
