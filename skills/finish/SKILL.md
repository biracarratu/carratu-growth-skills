---
name: finish
description: Use ao concluir uma etapa ou a entrega final de uma ferramenta desenvolvida com Claude (CRM, automação, dashboard, app interno). Gera o manual de uso em PowerPoint com prints reais das telas e o rascunho do e-mail de finalização para o cliente ou time.
---

# FINiSH

Quando o usuário chamar FINiSH (ou pedir para "fechar", "finalizar" ou "entregar" uma ferramenta construída na sessão), gere dois entregáveis sobre essa ferramenta:

1. **Manual de uso em PowerPoint (.pptx)**, com prints reais das telas.
2. **E-mail de finalização** com os pontos fortes da ferramenta, em texto pronto para revisar e copiar.

O manual sai em PowerPoint porque é o formato mais usado por times comerciais e de operação para treinamento. Os prints são obrigatórios: cada passo do manual mostra a tela real. Nunca descreva uma tela que não foi capturada.

## 0. Configuração da marca (uma vez por cliente)

A skill é neutra. Antes da primeira entrega para um cliente, confirme estes parâmetros. Procure primeiro nos arquivos do projeto (um `BRAND.md`, `brand.json`, manual de marca ou manual anterior) e só pergunte o que faltar:

| Parâmetro | Exemplo | Padrão se ninguém informar |
|---|---|---|
| Nome do cliente / empresa | "Empresa X" | pergunte |
| Autor e cargo (assinatura) | "Nome, Consultor de Growth" | pergunte |
| Modelo de referência (.pptx) | manual anterior do cliente | sem modelo: use o padrão visual da seção 4 |
| Logo | arquivo PNG/SVG | sem logo |
| Paleta | cores da marca | paleta escura da seção 4 |
| Pasta de destino | pasta da ferramenta no projeto | diretório de trabalho atual |
| Destinatários do e-mail | área ou pessoas | pergunte |

Se o projeto não tiver um arquivo de marca, ofereça salvar as respostas num `BRAND.md` na pasta do projeto para as próximas entregas.

## 1. Levantar o contexto

Consulte o que já existe antes de perguntar:

- Documentos do projeto ligados à ferramenta (specs, README, notas de sessão, manuais anteriores).
- Código e pasta da ferramenta, se estiverem acessíveis.
- A conversa atual: o que foi construído, decisões e problemas resolvidos.

Reúna: nome oficial da ferramenta, objetivo, problema que resolve, público (perfil e área), passo a passo de uso, limitações, onde está disponível (link, repositório, plataforma) e destinatários do e-mail. Pergunte apenas o que faltar, em uma pergunta objetiva. Nunca invente métricas, números ou nomes.

## 2. Capturar os prints

Sem print, não há passo. Antes de montar os slides:

- Liste as telas do fluxo em ordem, uma por passo.
- Capture cada tela em alta resolução (deviceScaleFactor 2 no navegador, ou captura nativa do sistema). Se a ferramenta estiver numa URL acessível ou rodando localmente, capture pelo navegador; se não for possível, peça ao usuário os arquivos de imagem.
- **Proteja dados pessoais**: borre ou troque nomes, telefones, e-mails, CNPJs e CPFs reais antes de usar. Informe na capa que os dados são fictícios ou borrados.
- Cada print recebe marcadores numerados (círculos 1, 2, 3...) sobre os elementos que o passo descreve.

## 3. Estrutura do manual

Se houver modelo de referência do cliente, duplique os slides dele para manter layout e tema. Sem modelo, siga esta ordem:

- **Capa**: pílula "Uso interno", título da ferramenta, subtítulo com o objetivo em uma frase, linha de versão, data e nota sobre dados borrados.
- **Visão geral em movimentos**: faixa com 5 a 7 etapas numeradas, cada uma com título curto e uma frase, e bloco "Importante" no rodapé.
- **Capítulos**: divisor por fase do fluxo, com número em círculo de destaque, título em caixa alta e frase de apoio.
- **Slides de passo**: título de ação, print à esquerda com círculos numerados, coluna à direita com a legenda numerada (título curto em negrito e uma linha de explicação), e bloco inferior "O que esperamos de você" ou "Importante".
- **Antes e depois**: dois prints lado a lado, quando houver mudança de comportamento.
- **Automático x decisão do usuário**: quatro cartões com rótulos coloridos (AUTOMÁTICO, VOCÊ DECIDE, ALERTA).
- **Casos reais e erros**: print do erro, causa e solução.
- **Encerramento**: resumo do fluxo e próximos passos.

Marcadores: "Novo (dd/mm)" para mudanças recentes, "Importante" para regras obrigatórias, "Atenção" para bloqueios e "Caso real" para exemplos verificados.

## 4. Padrão visual (quando o cliente não tiver o seu)

- Fundo preto ou cinza-chumbo (`161616` ou `000000`), texto branco (`FFFFFF`) e cinza claro (`B4B4B4`) para apoio.
- Destaque dourado (`C8B48A`) para números, títulos de capítulo e círculos da legenda.
- Verde (`7FB89A`) para status positivo, vermelho suave (`D9897F`) para alertas, azul-acinzentado (`9DB4CC`) para informação.
- Corpo entre 12 e 16 pt; legendas do print entre 10 e 12 pt.
- Logo do cliente no canto inferior direito (se houver) e rodapé com o nome do manual e o número da página.
- Margens mínimas de 0,5 polegada. Sem faixas decorativas e sem linha sob títulos.

Se o cliente tiver paleta própria, ela substitui estas cores mantendo os mesmos papéis (fundo, texto, destaque, positivo, alerta, informação).

Para gerar o arquivo, siga a skill de PowerPoint disponível na sessão (por exemplo, `pptx`) e valide o arquivo antes de entregar.

## 5. Verificação antes de entregar

- Renderize todos os slides em imagem e confira: texto cortado, sobreposição com o print, legenda fora de ordem, número de página errado.
- Todo passo tem print real correspondente, e todo print tem legenda numerada.
- Nenhum dado pessoal real aparece nos prints.
- Cada ponto forte do e-mail corresponde a uma função mostrada no manual.
- Não restam textos de exemplo, colchetes ou marcadores sem preencher.
- Links conferidos ou marcados para conferência.

## 6. E-mail de finalização

Entregue um rascunho com:

- **Assunto**: "[Nome da ferramenta] finalizada e pronta para uso".
- Abertura curta anunciando a finalização e o objetivo.
- Três pontos fortes, cada um ligado a uma demanda concreta da área destinatária.
- Como acessar e onde está o manual (arquivo ou link).
- Próximo passo pedido aos destinatários, se houver.
- Assinatura configurada na seção 0.

Tom profissional e objetivo. **Não envie**: entregue o texto para o usuário revisar.

## 7. Salvar e entregar

- Salve o manual `.pptx` e o e-mail `EMAIL_FINALIZACAO.md` na pasta de destino configurada (de preferência a pasta da ferramenta, para que sigam junto com o código no repositório).
- Envie o `.pptx` ao usuário com uma linha de resumo: número de slides, número de prints e onde está salvo.
