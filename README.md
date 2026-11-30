# Carratu Growth Skills

Coleção aberta de **skills para o Claude** voltadas a trabalhos de Growth Marketing e Vendas, em cenários B2B e B2C. Cada skill empacota um processo que uso na consultoria: do diagnóstico à entrega para o cliente.

> *Open collection of Claude skills for Growth Marketing and Sales work (B2B and B2C). Skills are written in Portuguese (pt-BR).*

## Skills disponíveis

| Skill | O que faz | Quando usar |
|---|---|---|
| [finish](skills/finish/SKILL.md) | Gera o manual de uso em PowerPoint, com prints reais das telas, e o rascunho do e-mail de finalização | Ao concluir uma etapa ou a entrega final de uma ferramenta construída com Claude |

Novas skills entram aqui conforme forem publicadas.

## Como instalar

### Claude Code (marketplace de plugins)

```
/plugin marketplace add biracarratu/carratu-growth-skills
/plugin install finish@carratu-growth-skills
```

### Claude.ai e app desktop

1. Baixe a pasta da skill (por exemplo `skills/finish`) e compacte em `.zip`, com o `SKILL.md` dentro da pasta.
2. No Claude, vá em **Configurações > Capacidades > Skills** e envie o arquivo `.zip`.

### Manual (Claude Code)

Copie a pasta da skill para `~/.claude/skills/` (uso pessoal) ou `.claude/skills/` dentro do projeto.

## Estrutura

```
carratu-growth-skills/
├── .claude-plugin/
│   └── marketplace.json   # catálogo de skills instaláveis
├── skills/
│   └── finish/
│       └── SKILL.md
├── LICENSE
└── README.md
```

## Contribuindo

Sugestões e melhorias são bem-vindas via *issues* ou *pull requests*. Ao propor uma skill nova, mantenha o padrão: uma pasta em `skills/<nome>` com `SKILL.md` (frontmatter `name` e `description`) e uma entrada em `.claude-plugin/marketplace.json`.

## Autor

**Ubirajara Carratu** · Growth Advisor na [Carratu Digital](https://carratu.com.br), mais de 20 anos em marketing B2B SaaS, automação, SEO, AEO e workflows com IA.

## Licença

[MIT](LICENSE)
