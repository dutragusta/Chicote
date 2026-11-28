# Chicote

Skill para agentes de IA que criam e revisam sites, landing pages e interfaces com foco em conversão, acessibilidade e desempenho.

[Português](#português) · [English](#english)

## Português

### Instalação

Requer Node.js 18 ou superior.

```bash
git clone https://github.com/dutragusta/Chicote.git
cd Chicote
npm install
npm run instalar
```

O instalador baixa o Chromium para as auditorias e cria um atalho para a skill no Claude Code. No Codex, Cursor ou outro agente que lê arquivos, indique o [SKILL.md](SKILL.md) como instrução para a tarefa.

### Uso

Em uma nova sessão do Claude Code, use `/chicote` e descreva o público, a oferta, a ação que a página deve incentivar e as referências visuais disponíveis.

```text
/chicote Crie uma landing page em HTML para uma barbearia. O público chega pelo celular e a ação principal é agendar pelo WhatsApp. Destaque serviços, preços e horários.
```

Para revisar uma página existente, indique o endereço ou arquivo e o que deseja melhorar.

### O que a skill entrega

- Página ou componente na tecnologia solicitada, com medidas de tipografia, contraste e áreas de toque adequadas ao público.
- Auditoria em Chromium com simulação de tela de 360 px, CPU mais lenta e rede limitada. A avaliação cobre visibilidade do botão principal, acessibilidade, desempenho e SEO.
- Pontuação de até 100, com 70 pontos de verificações automatizadas e 30 de uma avaliação documentada. A skill prevê até cinco rodadas de revisão.
- Ficha do projeto, mapa de composição, resultados das medições e prompts para imagens que ainda precisam ser produzidas.

### Comandos

| Comando | Para que serve |
| --- | --- |
| `npm run teste` | Executa a auditoria nos exemplos incluídos. |
| `npm run chicotada -- exemplos/barbearia.html --publico geral` | Audita uma página local. Também aceita uma URL no lugar do arquivo. |
| `npm run medidas -- --publico idoso --aparelho fraco --titulo "Agende seu horário" --letra 0.6` | Calcula medidas para o público e o aparelho indicados. |
| `npm run pexels -- --busca "barber chair warm light" --quantos 6 --larguras 640,1280` | Busca imagens no Pexels nos tamanhos informados. |

### Estrutura

| Caminho | Conteúdo |
| --- | --- |
| [SKILL.md](SKILL.md) | Instruções e fluxo de trabalho para o agente. |
| [referencias/](referencias/) | Guias de composição, acessibilidade e desempenho. |
| [modelos/](modelos/) | Modelos para a ficha do projeto, a composição e os prompts de imagem. |
| [efeitos/](efeitos/) | Efeitos visuais reutilizáveis. |
| [scripts/](scripts/) | Instalação, cálculo de medidas, auditoria e busca de imagens. |
| [exemplos/](exemplos/) | Páginas de demonstração e vitrine de efeitos. |

## English

Chicote is an AI agent skill for building and reviewing conversion-focused, accessible web interfaces. It audits pages in Chromium with a simulated 360 px viewport, slower CPU and constrained network. The score combines 70 points from automated checks with 30 points from a documented rubric.

Install with Node.js 18 or later by following the [installation commands](#instalação). Start a fresh Claude Code session and use `/chicote` with your audience, offer, intended action and visual references. With other agents, point to [SKILL.md](SKILL.md). You can also provide an existing page to review.

## Licença

[MIT](LICENSE).
