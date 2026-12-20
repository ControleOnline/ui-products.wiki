# Preço automático — Mercado Livre

Tela de configuração do preço automático no Mercado Livre (ui-products#57, protótipo Design/UX aceito).

- **Rota:** `MercadoLivreAutoPricingPage`, em `/mercado-livre/preco-automatico/:ProductId?`. Sem `ProductId`, abre o **Padrão da empresa**. Com `ProductId`, abre **Por produto**, com seletor para trocar de escopo. A entrada fica no cartão "Preço automático" do resumo do produto.
- **Herança:** no produto, cada campo mostra "Padrão da empresa" (herdado) ou "Personalizado", com a ação "Usar padrão". Só os campos personalizados são gravados no produto.
- **Gravação:** nas configurações da empresa (`configs`, módulo 4):
  - `mercado-livre-auto-pricing`: JSON com o padrão da empresa;
  - `mercado-livre-auto-pricing-overrides`: JSON `{productId: parcial}`, no mesmo formato de `product-packaging-overrides`.
  A automação (api-platform-products#72, api-platform-integration#413) lê essas mesmas chaves.
- **Regras puras:** `src/react/domain/mercadoLivreAutoPricing.js` (testes em `src/tests/react/domain/mercadoLivreAutoPricing.test.mjs`).

## Textos e cores
- **Textos:** todos vêm de traduções, `global.t?.t('products', 'auto_pricing', <chave>)` (137 chaves, inclusive as mensagens de validação). O texto pt-BR é semeado pela migration `Version20261220200000` do api-platform-integration (staging/produção). No dev, as linhas foram revisadas direto no tenant.
- **Cores:** vêm do tema. O selo usa o token `mercadoLivre` e, sem ele, `warning`. As superfícies usam `surface` (sem ele, `background`); o texto sobre a cor principal usa `onPrimary`.
- **Guarda:** um teste em `mercadoLivreAutoPricing.test.mjs` (rodado no job `domain-tests`) falha se aparecer cor hex, superfície branca ou texto em português nos arquivos da tela.

## Seções
| Seção | Regras |
| --- | --- |
| Preço automático | Ligado por padrão. Estratégia Ganhar / **Empatar** (padrão) / Otimizar lucro (% acima do catálogo). Fora do catálogo tem regra separada: mais alto, sem baixar. |
| Custo e preço mínimo | Custo total = fornecedor + impostos + taxas + frete + embalagem (endpoint `.../products/{id}/costs`). Preço mínimo = custo total + margem mínima. Barras custo × mínimo × atual. Custo estimado é sinalizado. |
| Promoções | Piloto ligado, meta de 100% em promoção, campanhas existentes do ML primeiro, cofinanciadas aceitas, promoção manual só como exceção, renovar N dias antes, máximo simultâneas, desconto mín./máx./exibido, subir o preço cheio até X%. Exemplo: cheio − desconto = final. |
| Queima Full | Faixas de idade no Full: até 2 meses −5%, 2–4 meses −10%, 4–6 meses −15% com baixa diária (configuráveis). Teto = custo total −5%. Sem data/idade no Full, nenhum degrau é aplicado. Custo estimado não libera o teto. |
| Mercado Livre Ads | Desligado por padrão. Começa na faixa 2–4 meses. Agressividade e orçamento diário por faixa, teto mensal. |
| Concorrência | Aviso Perdendo para concorrência + preço para ganhar. O ajuste automático só acontece na estratégia Ganhar e acima do mínimo. |
| Movimentos | Só no produto: antes/depois de cada ação do piloto. |

## Dados que dependem da integração
O anúncio passa a trazer `full_entry_date`/`full_age_days`, `price_to_win`, `promotions` e `auto_pricing_movements` quando a integração os expõe. Até lá, a tela mostra os estados "sem dados", sem inventar valores.

## Smoke
`app-community/smoke/screens/mercadolivre-auto-pricing.smoke.cjs`.
