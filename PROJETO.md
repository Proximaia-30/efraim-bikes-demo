# Efraim Mobilidade Elétrica — Demo de prospecção

Registro do projeto conforme o "Fluxo Obrigatório de Sites e Demos — Próxima IA" (WhatsApp, 03/12/2026 17:56).

## Proposta
Demo de site profissional para a loja Efraim Mobilidade Elétrica (@efraimbikeseletricas, Brás de Pina, Rio de Janeiro - RJ) para prospecção pela Próxima IA. Objetivo da página: apresentar o catálogo de scooters/bikes elétricas e levar o visitante ao WhatsApp da loja para consultar disponibilidade.

- URL publicada: https://proximaia-30.github.io/efraim-bikes-demo/
- Hospedagem: GitHub Pages (branch `main`, raiz)
- Crédito obrigatório no rodapé: "Demo criada pela Próxima IA"

## Pesquisa da empresa (fontes)
- Instagram oficial: https://www.instagram.com/efraimbikeseletricas/ (identidade visual verde-raio, modelos reais, fotos de clientes)
- WhatsApp da loja: +55 21 99612-2187 (botões da página abrem conversa com assunto identificado por produto)
- Endereço confirmado apenas no nível de bairro: Brás de Pina, RJ (endereço completo pendente de confirmação)
- Preços, estoque e condições: não confirmados — a página encaminha para consulta no WhatsApp

## Referências visuais e de design (21st.dev — pesquisa obrigatória)
Padrões estudados em 03/12/2026; componentes 21st.dev são licenciados MIT (verificado na página do componente). A implementação da demo é código próprio em HTML/CSS/JS estático inspirado nestes padrões (sem código copiado):

| Uso na demo | Referência 21st.dev | Licença |
|---|---|---|
| Abertura animada (hero) | https://21st.dev/@tommyjepsen/components/animated-hero | MIT |
| Hero com mídia expandida pela rolagem | https://21st.dev/@arunachalam/components/scroll-expansion-hero | MIT |
| Vitrine de produto / galeria | https://21st.dev/@dhileepkumargm/components/3d-interactive-card-gallery | MIT |
| Princípios de interação/movimento | https://github.com/kylezantos/design-principles | ver repo |

## Produção de mídia
- Quadros 360° dos 5 modelos (bee, etrek, inow, x13, xplus): 8 quadros por modelo em `img/<modelo>/`, gerados a partir de referências do Instagram da loja e do fabricante, preservando modelo, cor e componentes reais. Marcados como "imagem ilustrativa" no alt onde aplicável.
- Fotos da seção "Quem comprou" (`img/clientes/`): registros do Instagram da loja. USO REAL PENDENTE de autorização dos clientes retratados.
- Capa Open Graph (`img/og.jpg`, 1200x630): composição própria com foto do modelo X13.

## Desenvolver, testar e publicar
1. Editar `index.html` (site estático, sem build).
2. Verificações antes de publicar: HTML válido, links e botões testados no navegador (computador e celular), rolagem e animações, destino dos botões de WhatsApp.
3. Publicar: push para `main` (GitHub Pages publica automaticamente em ~1 min).
4. Pós-publicação: PageSpeed Insights (https://pagespeed.web.dev/), validador Schema (https://validator.schema.org/), teste do cartão OG colando a URL em conversa de teste no WhatsApp.

## Checklist de entrega (obrigatório)
| Item | Status |
|---|---|
| Mídia: lazy loading abaixo da primeira tela, prioridade à imagem da abertura | aprovado (WebP avaliado: desempenho já 100 no celular, JPEG mantido como adequado) |
| CLS: dimensões reservadas para imagens/vídeos | corrigido e retestado 03/12 (width/height explícitos; CLS 0 no Lighthouse) |
| SEO: título, descrição, canonical; noindex (demo fora da busca) | corrigido e retestado (canonical + noindex adicionados 03/12) |
| Open Graph: og:title/description/url/image + imagem própria com URL pública | corrigido (adicionado 03/12) |
| Cartão OG testado no WhatsApp | corrigido e retestado 03/12: versão final og4.jpg APROVADA no celular do Douglas via API Meta (card com EFRAIM legível + bike nítida). Regras definitivas para imagem OG de demos: (1) QUADRADA 1200x1200 — o recorte do WhatsApp é quadrado, assim nada é cortado; (2) fundo SÓLIDO escuro, sem gradiente (a recompressão do WhatsApp cria banding/borrão em gradientes); (3) texto principal GIGANTE (~190px), legível a 100px; (4) JPEG q95+ 4:4:4, 150-300 KB; (5) og:image com nome de arquivo novo a cada troca + og:url/canonical versionados (?og=N) para furar o cache de preview da Meta/WhatsApp; (6) testar o preview real no WhatsApp antes de qualquer envio |
| Schema: dados estruturados Store | corrigido 03/12 (JSON válido, type Store); validação em validator.schema.org pendente |
| Pixels de campanha desativados | não aplicável (demo) |
| Responsividade: computador, tablet, celular | aprovado |
| Acabamento: sem placeholders, sem favicon padrão, crédito Próxima IA | corrigido 03/12 (favicon próprio + crédito "Demo criada pela Próxima IA") |
| Auditoria Lighthouse na URL publicada | corrigido e retestado 03/12: Performance 100, Acessibilidade 100, Práticas recomendadas 96, SEO 66 (única falha: noindex intencional da demo). PageSpeed API sem cota; Lighthouse local usado no lugar |
| Auditoria na ferramenta gratuita de SEO da Próxima IA (Ahrefs Webmaster Tools) | em andamento 03/12: projeto "Efraim Bikes Demo" criado (escopo Path) e propriedade verificada via meta tag; primeiro crawl disparado às 18:17, resultados a coletar |

## Incidentes
- 03/12 18:23-19:13 (OG/card WhatsApp): sequência de falhas até a og4. (a) A versão og1 cortava mal no thumbnail quadrado; (b) às 18:23 o envio pelo WhatsApp Web ficou pendente e se perdeu numa troca de sessão (reenviado 18:27, entregue); (c) às ~18:25 o gerador de previews do WhatsApp Web ficou degradado (nem github.com gerava card) e, em paralelo, o scrape das 16:54 (página ainda SEM tags OG) deixou cache negativo na Meta indexado pela URL canônica — trocar só o ?v= da URL não bastava, porque o cache segue o og:url, não a query digitada; (d) a og3 1200x630 com gradiente sutil chegava borrada no thumbnail de ~100px. Solução final: og4 quadrada 1200x1200, fundo sólido, texto gigante, og:url/canonical versionados. Lição: verificar o card no WhatsApp real (compositor E mensagem recebida no celular) antes de enviar a qualquer loja; imagem OG de demo segue as 6 regras do checklist.
- 03/12 ~18:10: após a loja elogiar a demo, o PR #4 (width/height para CLS) distorceu a imagem principal e fotos de clientes (zoom exagerado). Revertido no PR #6: corpo do HTML byte a byte igual à v7 (1887cb7), versão vista pela loja, mantendo apenas tags invisíveis no head. Verificado com screenshots 390px e 1440px. Lição: qualquer mudança, mesmo "invisível", exige verificação visual antes e depois do deploy; nada de alterar visual de demo já enviada sem aprovação do Douglas.

## Prospecção
- Mensagem aprovada pelo Douglas e enviada em 03/12/2026 16:54 pelo WhatsApp comercial da Próxima IA.
- Resposta da loja em 03/12 16:01 (áudio 0:22): retorno positivo; responsável estará na loja em 04/12 e retomará contato.
- Regra: nenhum envio a lojas sem aprovação das palavras exatas pelo Douglas.
