# V Infinitum

Player de vídeo de vendas para embutir em páginas, com um painel para configurar cada vídeo. É HTML, CSS e JavaScript puros, sem servidor e sem build. **O repositório é público.**

Status: parado. Não comece trabalho aqui sem uma issue aberta ou um pedido do dono.

## Comece aqui

1. O que fazer está nas issues deste repositório.
2. O desenho do painel e do player está em `docs/superpowers/specs/2026-09-03-vsl-player-design.md`. A lista de parâmetros de lá está incompleta: a completa está no código.

## Mapa

| Caminho | O que mora ali |
| --- | --- |
| `index.html` | O painel: biblioteca, configuração e código de embed |
| `player.html` | O player que vai dentro da página de vendas |
| `storage.js` | O formato do vídeo e a gravação no `localStorage`, usados pelos dois |
| `theme.css` | Cores e fonte, usadas pelas três páginas |
| `guia.html` | A página pública que ensina a construir o player |

## Comandos

| Tarefa | Comando | Nota |
| --- | --- | --- |
| Ver no navegador | `npx http-server -p 3000` | Abra `/index.html`, `/player.html` ou `/guia.html` |

Não há testes, lint nem build: confira no navegador.

## Limites

- Peça o sim antes de: `npx vercel --prod`, que publica o site.
- Nunca versione vídeo, link de checkout, ID de pixel nem dado de cliente.
- Não acrescente framework, dependência nem servidor: ser só arquivos estáticos é a proposta do produto.

## Armadilhas

- **O painel e o player só se falam pela URL.** Opção nova precisa entrar em quatro lugares: `defaultConfig()` em `storage.js`, o campo e a montagem da URL em `index.html`, e a leitura em `player.html`.
- **Embed já colado não se atualiza.** A configuração vai dentro da URL, então mudar o painel não muda a página de quem já usa. Não renomeie nem remova parâmetro.
- **Vídeo enviado do computador só funciona naquela aba.** O painel cria um endereço temporário. Para embutir, use a URL de um MP4 hospedado.
- **O pixel não envia nada a serviço externo.** O player só dispara o evento `vinfinitum:pixel` na própria janela.

## Antes de entregar

- Teste no navegador o painel e o player com um vídeo por URL, sem erro no console.
- Mudou como o player funciona? Atualize o `README.md` e o `guia.html`.
