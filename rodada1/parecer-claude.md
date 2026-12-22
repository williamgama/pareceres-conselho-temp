# Parecer — Claude

> Parecer do Claude — íntegra do arquivo MD baixado (dossie-renda-rapida-dez-2026.md).

---

# Dossiê de renda rápida, Brasil, 22 a 25/12/2026

Análise independente, escrita em 21/12/2026. Cada dado externo tem link. O que é estimativa minha está marcado como **[EST]**. O que não consegui verificar está marcado como **[NÃO VERIFICADO]**.

## 0. Leitura honesta antes dos planos

**1. Primeira venda até 24 ou 25/12 é possível, mas não garantida, e lucro nessa janela é improvável.** A conta abaixo mostra por quê.

Taxa do checkout (Kiwify): 8,99% + R$ 2,49 por venda, igual para Pix, cartão e boleto, mais R$ 3,67 por saque ([AbacatePay, 16/12/2026](https://www.abacatepay.com/blog/kiwify-ou-cakto)). Líquido por venda (cálculo meu):

| Preço | Taxa | Líquido |
|---|---|---|
| R$ 19,90 | R$ 4,28 | R$ 15,62 |
| R$ 24,90 | R$ 4,73 | R$ 20,17 |
| R$ 29,90 | R$ 5,18 | R$ 24,72 |
| R$ 47,00 | R$ 6,72 | R$ 40,28 |

CPC máximo de equilíbrio = taxa de conversão × líquido. Com líquido de R$ 24,72: conversão de 1% permite CPC de R$ 0,25; 2% permite R$ 0,49; 3% permite R$ 0,74; 5% permite R$ 1,24.

CPC no Brasil, segundo fontes de agência (não oficiais do Google, divergentes): educação/cursos R$ 1 a 4 ([André Rocha](https://andrerochaconsultor.com.br/trafego-pago/quanto-custa-google-ads-brasil-2026/)); faixa geral R$ 1,80 a 8,50 ([Pasquale](https://giorgiopasquale.com/blog/benchmarks-paid-ads-brasil/)); mediana do lance de topo em 103 setores de cerca de R$ 4,96, sendo lance de topo diferente de CPC pago ([Arcwords/Ciclicko, out/2026](https://arcwords.com.br/blog/quanto-custa-anunciar-no-google-ads/)).

Não achei fonte para a conversão de produto de baixo ticket em tráfego frio. Uso **1% a 3% [EST]**. Com isso, anúncio de busca para ticket abaixo de R$ 50 tende a custar mais do que devolve, salvo palavras de cauda longa muito baratas e página muito boa. Portanto:

- o anúncio é **teste de demanda com teto de gasto**, não máquina de lucro;
- o caminho de primeira venda mais provável é **distribuição direta em comunidades do público** mais um **gerador gratuito de captação**, com anúncio como reforço;
- cada produto deve ter degrau acima (bundle, versão por segmento, serviço) para o CAC fazer sentido.

**2. O gargalo de "no ar amanhã" é cadastro, não produto.** Conta no checkout (verificação de identidade, CPF ou CNPJ), conta de anúncios (cartão em nome do titular, possível verificação do anunciante) e aprovação do produto na plataforma. Não consegui levantar o tempo real dessas aprovações **[NÃO VERIFICADO]**. Isso entra na primeira noite.

**3. Reembolso é direito.** O CDC art. 49 dá 7 dias corridos de arrependimento em compra online, e a doutrina prática o aplica a produto digital, ainda que parcialmente consumido ([Advocacia Reis](https://advocaciareis.adv.br/blog/consumidor/direito-de-arrependimento/), [Câmara dos Deputados, art. 49](https://www2.camara.leg.br/atividade-legislativa/comissoes/comissoes-permanentes/cdc/apresentacoes-em-eventos/apresentacoes-de-convidados-em-eventos-em-2023/alto-custo-para-remarcacao-ou-cancelamento-de-passagens/apresentacao-procon/view)). Use garantia de 7 dias e reserve **5% a 10% [EST]** da receita como reembolso. Não sou advogado.

**4. Preços de concorrentes: não recuperados.** As páginas do Hotmart carregam preço por JavaScript e o ambiente não leu. Os concorrentes abaixo estão confirmados como existentes (título, oferta, link), mas o **preço de cada um está [NÃO VERIFICADO]**. Tarefa 1 dos agentes: capturar preço no navegador e consultar o [Centro de Transparência de Anúncios do Google](https://adstransparency.google.com) e a busca ao vivo para ver anúncios reais por palavra-chave. Os preços sugeridos abaixo são hipóteses a calibrar contra essa captura.

## 1. Infra comum a todas as estratégias

**Checkout (dados verificados):**

| Plataforma | Taxa | Liberação Pix | Saque | Observação |
|---|---|---|---|---|
| Kiwify | 8,99% + R$ 2,49 | 2 dias corridos; cartão 15 dias | R$ 3,67 | reserva de 4% por 30 dias ([AbacatePay](https://www.abacatepay.com/blog/kiwify-ou-cakto), [Ecarts](https://ecarts.com.br/financas/hotmart-kiwify-e-eduzz-em-2026-taxas-prazos-e-qual-escolher/)) |
| Hotmart | 9,9% + R$ 2,49 (até R$ 99.999 por ano) | 2 dias corridos; cartão 30 dias | R$ 1,99 | tem marketplace com tráfego orgânico ([Entrega Digital](https://entregadigital.app.br/artigos/a-taxa-que-o-hotmart-nao-anuncia-e-que-esta-comendo-sua-margem)) |
| Cakto | Pix 0% + R$ 2,49 | D+1 | n/d | dado vem de blog de um gateway concorrente: conferir no painel |

Recomendação: **Kiwify como checkout principal** do funil pago. Hotmart como segunda vitrine para tráfego orgânico do marketplace (nos nichos abaixo já existem concorrentes ali). Pix é 64% das transações na base do Asaas em 2026 ([Asaas](https://blog.asaas.com/release/pix-domina-64-das-transacoes-na-base-do-asaas/)), então Pix precisa estar ativo no checkout.

**Landing:** Cloudflare Pages ou Hostinger, uma página por produto, com política de privacidade, contato, termos e garantia visíveis (isso também protege a conta de anúncios: o Google exige destino funcional e coerente com o anúncio, e [violações de destino geram aviso de pelo menos 7 dias antes de suspensão](https://support.google.com/adspolicy/answer/6368661?hl=pt-BR)).

**Google Ads:** fontes secundárias indicam que o Google analisa anúncios responsivos de pesquisa em tempo real, e os que estão em conformidade podem rodar quase de imediato ([Google, anúncio de produto](https://business.google.com/br/accelerate/announcements/faster-ad-creation-with-real-time-policy-reviews/); data da novidade não confirmada). Contas novas podem ter impressões limitadas no começo (fonte secundária, confiança baixa). A verificação do anunciante pode ser exigida ([ajuda do Google](https://support.google.com/google-ads/answer/2375414)). Regra de ouro: **nunca abrir conta nova para substituir uma suspensa**, e usar cartão no nome do titular. Não use nichos de serviços financeiros regulados: o Google passou a exigir verificação de anunciante financeiro no Brasil ([O Globo/GDA, jul/2026](https://gda.com/detalle-de-la-noticia/?article=6130201)). Planilha de controle não é produto financeiro regulado, mas evite linguagem de crédito, investimento ou ganho garantido.

**Dados e LGPD:** captura de e-mail só de maiores de idade, com consentimento claro e opção de descadastro.

---

## E1. Radar do Teto do MEI 2027 (planilha + simulador gratuito)

**Veredito: lançar primeiro.** É a única ideia com gatilho de notícia fresco e demanda explícita.

### 1) Demanda
- **Quem paga:** MEI e quem pensa em abrir MEI, que precisa saber se estoura o limite de 2027 e quanto paga de DAS.
- **Gatilho verificado:** a Lei Complementar 238/2026, sancionada em 21/10/2026, eleva o teto do MEI de R$ 81 mil para **R$ 110 mil em 2027** (R$ 9.166,67 por mês) e R$ 140 mil em 2028, permite **até dois empregados** e entra em vigor em 1º/01/2027 ([Cora](https://www.cora.com.br/blog/limite-mei-2025/), [Contábeis sobre a resolução do CGSN](https://www.contabeis.com.br/noticias/81223/mei-cgsn-oficializa-teto-de-r-110-mil-e-novas-regras-para-janeiro-de-2027/), [Agilize](https://agilize.com.br/blog/abrir-sua-empresa/faturamento-do-mei/), [Mixvale, 21/12/2026](https://www.mixvale.com.br/2026/12/21/limite-de-faturamento-do-mei-sobe-para-r-110-mil-em-2027)).
- **Regra de transição, que gera dúvida real:** quem passou de R$ 81 mil em 2026 sai do MEI em 1º/01/2027, e o Sebrae descreve a faixa até R$ 97.200 com DAS complementar ([Sebrae](https://bibliotecas.sebrae.com.br/chronus/ARQUIVOS_CHRONUS/bds/bds.nsf/c6394a0f8cc59a3e28135f04ee538cef/$File/19527.pdf)). Acima de 20% do teto (R$ 132 mil em 2027) há desenquadramento retroativo ([Tribuna do Planalto](https://tribunadoplanalto.com.br/mei-em-2027-o-que-muda-com-a-reforma-tributaria-e-o-novo-limite-de-faturamento/)).
- **DAS 2027:** 5% do salário mínimo mais R$ 1 (ICMS) ou R$ 5 (ISS). A previsão é de R$ 89,05 a R$ 94,05 **se** o mínimo for R$ 1.741, valor do projeto de Orçamento; o oficial depende do decreto ([Cora](https://www.cora.com.br/blog/limite-mei-2025/)). A primeira guia nova vence em 20/02 ([Facilite](https://www.facilite.co/salario-minimo-2027)). **Incerteza:** o valor do salário mínimo ainda não é definitivo nas fontes que li.
- **Dor:** o Sebrae diz que a falta de controle financeiro é o principal alerta e um dos principais motivos de fechamento de pequenas empresas.
- **Alerta de fonte:** uma matéria do A Tarde dizia que o projeto estava parado na Câmara ([A Tarde](https://atarde.com.br/brasil/limite-do-mei-avanca-com-r-16-bilhao-e-pode-aumentar-faturamento-1401486)); é anterior à sanção. Fontes posteriores confirmam a lei. Os agentes devem reconferir a Receita/Portal do Simples antes de publicar.

### 2) Concorrentes já anunciando e vendendo (link e oferta; preço **[NÃO VERIFICADO]**)
- [Limite 81K, planilha que impede o MEI de estourar o faturamento](https://hotmart.com/pt-br/marketplace/produtos/planilha-inteligente-de-controle-financeiro-com-dashboard-automatico-para-mei-lls/L103919042E): entradas, saídas, dashboard.
- [Kit MEI completo 2026](https://hotmart.com/pt-br/marketplace/produtos/kit-mei-completo-contas-caixa-limite-do-mei-e-funcionario-numa-planilha-so-2026/C108753941K): fluxo de caixa, DAS e limite de 2026 e 2027, estoque, funcionário. Cita calculadoras gratuitas em holeru.com.br como isca.
- [Kit Finanças MEI 2026](https://hotmart.com/pt-br/marketplace/produtos/kit-financas-mei-2026-e-book-planilha-de-controle-financeiro/C105973886Q), [Planilha de Gestão MEI 2026](https://hotmart.com/pt-br/marketplace/produtos/planilha-de-gestao-mei-2026-bm-assessoria-empresarial/H105924604Y), [MEI Organizado](https://hotmart.com/pt-br/marketplace/produtos/hagsxd-mei-organizado-bl23i/P105954391G).
- **Leitura:** nicho **já povoado**. Quem entra tarde só vence com especificidade: o foco é a **transição R$ 81 mil para R$ 110 mil**, o que muda com dois empregados e a data do primeiro DAS novo, com números e datas conferidos. O concorrente que já cita 2027 sinaliza que o gancho não é exclusivo.

### 3) Funil
- **Isca gratuita:** "Simulador do Teto MEI 2027" (uma página: digita faturamento de 2026 e a média mensal prevista para 2027, mostra se estoura, qual DAS complementar e a data limite). Captura e-mail e WhatsApp com consentimento.
- **Oferta:** planilha completa na tela de resultado e por e-mail.
- **Segmentos:** (a) MEI que faturou entre R$ 81 mil e R$ 97,2 mil em 2026 (urgência máxima); (b) MEI que vai contratar funcionário; (c) quem vai abrir MEI em janeiro.

### 4) Produto rápido
- **Escopo mínimo vendável:** Google Sheets e Excel com abas de lançamento de receitas e despesas, painel do limite anual (2027 e transição 2026), DAS com parâmetro de salário mínimo editável (não fixar R$ 1.741), módulo de um ou dois empregados, formação de preço simples, guia de uso em PDF de 4 páginas e aviso de que não substitui contador.
- **Produção com agentes:** 3 a 5 horas (planilha, simulador em JavaScript na Cloudflare, landing, textos). Um humano revisa as fórmulas e as regras tributárias antes de vender.
- **Preço hipótese:** **R$ 27,90** de lançamento, âncora R$ 47 **[EST; calibrar com captura de preços]**.

### 5) Checkout
Kiwify (Pix, cartão e boleto). Líquido a R$ 27,90: R$ 22,90. Pix libera em 2 dias corridos, então uma venda de 24/12 fica sacável por volta de 26/12, e o saque Pix cai em minutos de segunda a sábado entre 8h e 20h ([Kinescope](https://kinescope.com/br/plataformas-de-infoprodutos/kiwify)).

### 6) Anúncio
- **Canal:** Google Search, campanha única de resposta ao responsivo, rede de pesquisa apenas, sem parceiros de pesquisa no começo.
- **Palavras (a validar no Planejador, que é gratuito com a conta):** "limite mei 2027", "teto mei 2027 110 mil", "mei estourou limite 2026", "planilha mei 2027", "planilha controle limite mei". Frase exata e de frase, com negativas: grátis, curso, MEI caminhoneiro, abrir mei passo a passo.
- **Orçamento de teste:** R$ 30 a 40 por dia por 3 dias (R$ 90 a 120). A R$ 1,50 por clique, são cerca de 20 a 27 cliques por dia **[EST]**.
- **Copy (ângulo):** "Passou de R$ 81 mil em 2026? Simule quanto paga de DAS complementar em 2027". Sem promessas de economia.
- **Precisa de aprovação/conta nova:** conta Google Ads (e eventual verificação do anunciante) e pixel/conversão. Alternativa orgânica: postar o simulador gratuito em grupos de MEI conforme as regras de cada grupo.

### 7) Métricas
- Ticket R$ 27,90; líquido R$ 22,90 (taxa + R$ 2,49 já incluídas); margem de contribuição cerca de 82%.
- CPA de equilíbrio = R$ 22,90 menos reserva de reembolso (7%, **[EST]**, R$ 1,60) = **cerca de R$ 21,30**.
- Conversão necessária no clique para equilibrar um CPC de R$ 1,50: **7%** (alta). Com a isca gratuita, o clique converte em lead (mais barato) e o e-mail converte depois.
- **Critério de matar:** R$ 120 gastos sem venda e sem pelo menos 15 leads capturados; ou CTR do anúncio abaixo de 3%.
- **Escalar:** CPA abaixo de R$ 18 em pelo menos 2 vendas, ou qualquer dia com venda por canal orgânico.

### 8) Autonomia
- **Agentes fazem sozinhos:** monitorar a Receita, o Portal do Simples e o decreto do salário mínimo e atualizar a planilha (a Kiwify permite atualizar o arquivo); relatório diário de termos de pesquisa; sugerir negativas; responder dúvidas por e-mail com base em FAQ; enviar a sequência de e-mails da isca.
- **Humano:** KYC, cartão, aprovação de cópia e das regras tributárias, reembolsos contestados, apelações do Google, decisão de escalar orçamento.
- **Rotina:** 08h relatório de gasto, termos e vendas; 12h checagem de políticas e do decreto; 20h decisão de pausar, manter ou subir.

### Cronograma
| Dia | Ação |
|---|---|
| Seg 21/12 (noite) | Cadastros: Kiwify (KYC), Google Ads (cartão), Cloudflare. Agentes capturam preços e anúncios concorrentes. |
| Ter 22/12 | Planilha v1 e simulador prontos até o início da tarde. Landing no ar. Campanha enviada para análise à noite. |
| Qua 23/12 | Campanha no ar. Posts em comunidades. Ajuste de palavras e negativas. |
| Qui 24/12 | Primeira janela de venda. Remarketing e e-mails da isca. |
| Sex 25/12 | Leitura final: manter, escalar ou pausar. |

**Custo inicial:** R$ 90 a 120 de anúncio, mais zero de infraestrutura (já existente). Domínio/subdomínio já pago.
**Riscos:** concorrência saturada (5 concorrentes só no Hotmart); regra tributária interpretada errado (mitigar com fonte e aviso); decreto do salário mínimo muda o DAS (parametrizar); política de anúncios (sem promessa); reembolso de 7 dias.
**Por que é rápido para nós:** planilha e simulador são código que os agentes escrevem em horas, o gatilho é de notícia, a Cloudflare e a Hostinger já estão pagas.

---

## E2. Lucro Real do Motorista e Entregador de App 2027

### 1) Demanda
- **Quem paga:** motoristas de Uber, 99, inDrive e entregadores que confundem faturamento com lucro.
- **Evidência:** a matéria do Terra de 7/11/2026, citando o app Visione Motorista, diz que motoristas de app podem gastar mais de R$ 5,5 mil por mês entre combustível, manutenção e depreciação, e que muitos não distinguem faturamento de lucro ([Terra](https://www.terra.com.br/economia/motorista-de-app-pode-gastar-r-55-mil-por-mes-so-para-trabalhar-app-ajuda-a-calcular-lucro-real,02b4377ba83b662646a0bf0ff8518edek9790jab.html)). Esse número é da matéria, não verifiquei a metodologia.
- **Gatilho de janeiro:** IPVA 2027. Paraíba e Piauí isentam motoristas de app e Minas mantém alíquota de 4% ([O Tempo, 17/12/2026](https://www.otempo.com.br/autotempo/2026/12/17/motorista-de-aplicativo-tem-isencao-de-ipva-em-2027)); o Piauí regulamentou os critérios ([Contábeis, 24/11/2026](https://www.contabeis.com.br/noticias/81115/ipva-2027-piaui-regulamenta-isencao-para-motoristas-de-aplicativo/)).
- **Concorrência gratuita forte:** educação financeira gratuita da 99Pay com Me Poupe ([Exame](https://exame.com/marketing/99pay-e-me-poupe-oferecem-cursos-de-educacao-financeira-para-motoristas-e-entregadores/)) e apps como [FinDriver](https://apps.apple.com/br/app/findriver/id6748662034) e Visione Motorista.

### 2) Concorrentes pagos (preço **[NÃO VERIFICADO]**)
- [Gestão Financeira para Entregadores e Motoristas por Aplicativo](https://hotmart.com/pt-br/marketplace/produtos/gestao-financeira-para-entregadores-e-motoristas-por-aplicativo/B99682595T) (planilha de ganhos, gastos, quilometragem, lucratividade).
- [Do Combustível ao Lucro](https://hotmart.com/pt-br/marketplace/produtos/do-combustivel-ao-lucro/U104684378R) (e-book do "Método das Caixinhas").
- **Leitura:** há oferta, mas pouca com foco em custo por quilômetro e reserva de IPVA, seguro e manutenção. O risco é o app gratuito que já faz parte disso.

### 3) Funil
- **Isca:** calculadora gratuita de "quanto me sobra por km rodado" (entrada: ganho do dia, km, preço do combustível, consumo; saída: lucro por km e por hora).
- **Segmentos:** motorista de carro, motoboy, entregador de bicicleta (parâmetros diferentes).
- **Canais de público:** grupos de motoristas (Facebook, WhatsApp, Telegram) com respeito às regras de cada grupo.

### 4) Produto
- **Escopo:** planilha com lançamento diário, custo por km, reservas mensais para IPVA (parâmetro por estado), seguro, manutenção e depreciação, meta de ganho líquido por dia, painel semanal, guia de 3 páginas. Sem promessa de renda.
- **Produção:** 3 a 4 horas com os agentes.
- **Preço hipótese:** **R$ 19,90 a R$ 24,90 [EST]**.

### 5) Checkout
Kiwify. A R$ 24,90, líquido de R$ 20,17.

### 6) Anúncio
- **Canal:** Google Search (intenção) e, como segunda frente, Meta, que exige conta e pode demorar mais. Por prazo, ficar só com Google.
- **Palavras:** "planilha motorista de aplicativo", "controle financeiro uber", "custo por km motorista app", "lucro real uber 99", "planilha entregador".
- **Orçamento de teste:** R$ 30 por dia por 3 dias.
- **Copy:** "Você roda 10 horas e não sabe quanto sobra. Calcule seu lucro por km". Sem prometer ganho.

### 7) Métricas
- Líquido R$ 20,17; reserva de reembolso 7% **[EST]** (R$ 1,40); CPA de equilíbrio cerca de R$ 18,70.
- CPC de equilíbrio com conversão de 2%: R$ 0,37; com 4%: R$ 0,75. Como as fontes dão CPC de R$ 1 ou mais para termos de educação, o anúncio sozinho provavelmente perde dinheiro. **Matar** o anúncio se R$ 90 forem gastos sem venda; manter o produto no orgânico.
- **Escalar** se aparecer CPA abaixo de R$ 15.

### 8) Autonomia
Agentes: atualizar alíquotas de IPVA por estado (fonte oficial das Sefaz), responder dúvidas, relatório de termos. Humano: KYC, aprovação de cópia, moderação de grupos de público.

### Cronograma
| Dia | Ação |
|---|---|
| 22/12 | Planilha v1 e calculadora gratuita. |
| 23/12 | Landing no ar, campanha pequena enviada. Posts orgânicos em grupos. |
| 24/12 | Primeira janela de venda orgânica. |
| 25/12 | Leitura e decisão. |

**Custo inicial:** R$ 0 a R$ 90 de anúncio.
**Riscos:** o app gratuito mata a conversão; promessa de renda é reprovada pelo Google; os grupos podem punir autopromoção; IPVA muda por estado (mitigar com parâmetro).
**Por que cabe:** mesmo molde de E1, reaproveitando a infraestrutura, landing e fluxo de captura.

---

## E3. Contas de Janeiro e Planner 2027 (volume com baixa diferenciação)

### 1) Demanda
Janeiro concentra IPVA, IPTU, matrícula, material escolar e a fatura de dezembro. Um concorrente do Hotmart usa exatamente esse gancho: [Planilha Financeira 2027 + Curso](https://hotmart.com/pt-br/marketplace/produtos/planilha-financeira-2027-curso/V108529204J). Não tenho dado de volume de busca **[NÃO VERIFICADO]**.

### 2) Concorrência
O de cima e todo o universo de planilhas financeiras pessoais, muitas gratuitas. **Nicho saturado.**

### 3 a 8) Resumo
- **Produto:** planilha de "contas de janeiro" com calendário de IPVA por estado (dado público que os agentes compilam e mantêm), lembretes e orçamento anual.
- **Preço hipótese:** R$ 14,90 a R$ 19,90 **[EST]**. Líquido a R$ 19,90: R$ 15,62.
- **Canal:** orgânico, vitrine no Hotmart e Kiwify; anúncio só se E1 e E2 provarem CPC baixo.
- **Papel:** produto de **upsell e bundle** de E1 e E2 (ex.: "Kit Janeiro do MEI"), não estratégia principal.
- **Métrica de matar:** zero vendas orgânicas em 5 dias.
- **Risco:** diferenciação baixa; o dado de IPVA muda por estado.
- **Custo inicial:** R$ 0.

---

## E4. Diagnóstico Local Automático (micro-SaaS que alimenta seu serviço)

### 1) Demanda **(evidência fraca, indireta)**
Existem auditorias de perfil do Google no Fiverr, por exemplo [esta](https://br.fiverr.com/twinklekaushal7/do-audit-your-google-business-profile) e [esta](https://br.fiverr.com/creativw_maryam/audit-your-google-business-profile-for-local-search), o que mostra que há oferta paga. Não achei dado de demanda brasileira nem de preço **[NÃO VERIFICADO]**. O Perfil da Empresa no Google é gratuito ([Shopify BR](https://www.shopify.com/br/blog/perfil-da-empresa-no-google)), então o argumento de venda é "diagnóstico pronto em minutos".

### 2) Concorrentes
Auditorias manuais de freelancers e agências. Preço **[NÃO VERIFICADO]**.

### 3) Funil
Landing com campo "nome do negócio e cidade", relatório de amostra gratuito (3 itens) e relatório completo pago. O relatório vira porta de entrada para o seu serviço de presença digital.

### 4) Produto
- **Escopo:** PDF de 2 a 4 páginas com completude do perfil, categorias, fotos, avaliações, horários, comparação com 3 concorrentes da região e plano de ação.
- **Dados:** usar **apenas a API oficial do Google Places**, com custo por chamada a confirmar **[NÃO VERIFICADO]** e crédito do GCP. Não fazer raspagem, que viola termos.
- **Produção:** 1 a 2 dias, a mais lenta das estratégias.
- **Preço hipótese:** R$ 19,90 a R$ 29,90 por relatório **[EST]**.

### 5) Checkout
Para micro-SaaS próprio, gateway com API Pix (Asaas, AbacatePay ou Mercado Pago). Taxa por Pix recebido varia, por exemplo R$ 0,80 ou 1% ([Asaas](https://blog.asaas.com/pix-cobra-taxa/amp/)); a conta pode exigir CNPJ. Mais código e mais risco de prazo que Kiwify, que serve se o relatório for entregue manualmente por e-mail.

### 6) Anúncio
"perfil google meu negócio", "melhorar perfil empresa google", "aparecer no google maps". CPC de serviços locais cita R$ 1,50 a R$ 6 em fonte de agência ([André Rocha](https://andrerochaconsultor.com.br/trafego-pago/quanto-custa-google-ads-brasil-2026/)). Teto de R$ 30 por dia.

### 7) Métricas
Ticket baixo com CPC alto: não fecha sozinho. Faz sentido só se 1 em cada 10 compradores contratar o serviço. **Matar** se R$ 120 gastos sem 2 relatórios vendidos.

### 8) Autonomia
Alta: o agente gera o relatório; o humano revisa o modelo de texto e atende os leads do serviço.

**Riscos:** custo da API, qualidade do relatório, dependência do Google.
**Probabilidade de primeira venda em 24 a 25/12:** baixa (B2B no feriado).
**Papel:** gerar leads para o seu negócio, não receita direta.

---

## E5. Simulador Sisu 2027, regra das 3 notas (janela de janeiro)

**Não cabe na meta de 24 a 25/12.** Está aqui porque tem o melhor calendário de pico, mas a primeira venda real está em 18 a 23/01. Se você quer rigor com o prazo, descarte-a.

### 1) Demanda
O MEC publicou em 18/12/2026 o edital do Sisu 2027: resultado do Enem 2026 em **18/01/2027**, inscrições de **19 a 23/01**, chamada regular em 29/01 e lista de espera até 02/02. A novidade é a possibilidade de usar a melhor média ponderada entre as notas de **Enem 2024, 2025 e 2026**, com até duas opções de curso, e a projeção é de cerca de 275 mil vagas ([Secom/gov.br](https://www.gov.br/secom/pt-br/acompanhe-a-secom/noticias/2026/12/inscricoes-do-sisu-2027-comecam-dia-19-de-janeiro), [Istoé](https://istoe.com.br/sisu-2027-inscricoes-datas-notas-enem), [FiiBrasil](https://fiibrasil.com/noticia/calendario-sisu-2027/)).

### 2) Concorrência
Ferramentas gratuitas já existem e o Gemini anunciou simulados gratuitos para o Enem ([O Liberal](https://www.oliberal.com/tecnologia-e-mercado/gemini-tera-simulados-gratuitos-para-o-enem-e-assistente-para-pequenos-negocios-1.1131768)). Não pesquisei concorrentes pagos **[NÃO VERIFICADO]**.

### 3 a 8) Resumo
- **Produto:** simulador de nota ponderada por curso com as 3 edições, histórico de notas de corte de edições anteriores (dados públicos do MEC) e planner de escolha de curso. Preço hipótese R$ 9,90 a R$ 14,90 **[EST]**.
- **Plano:** de 28/12 a 17/01, captar lista gratuita ("avise-me quando as notas saírem") e vender na janela de 18 a 23/01. Anúncio só nessa janela, com orçamento maior e dados de intenção.
- **Risco:** produto gratuito dominante; sazonalidade curta; público jovem com pouco acesso a cartão (Pix resolve).
- **Custo inicial:** R$ 0 até a janela.

---

## E6. Descartada após a pesquisa: precificação para vendedores de marketplace

Eu havia considerado a planilha de precificação para Shopee e Mercado Livre. **Descartei.**
- Já existem várias pagas no Hotmart: [Nova Regra ML e Shopee](https://hotmart.com/pt-br/marketplace/produtos/planilha-de-precificacao-nove-regra-mercado-livre-e-shopee/E104388950I), [PrecificaPro](https://hotmart.com/pt-br/marketplace/produtos/precificacao-de-produto-marketplace-2026-atualizada/V104373593A), [Kit Precificação Inteligente](https://hotmart.com/pt-br/marketplace/produtos/kit-precificacao-inteligente-descubra-o-preco-certo-e-lucre-mais/D101644762B), além de nichos como [impressão 3D](https://hotmart.com/pt-br/marketplace/produtos/planilha-de-precificacao-de-impressao-3d-shopee-e-mercado-livre/Q104477531T).
- Há alternativas **gratuitas** fortes: a [planilha multicanal da Tributei](https://tributei.net/?p=20008), as calculadoras gratuitas do TagPrice e o plano de R$ 7,90 por mês do Vendedor Lucrativo ([Jivochat](https://www.jivochat.com.br/blog/ecommerce/calculadoras-de-lucro-e-de-taxas-para-shopee-e-mercado-livre.html)), e a JoomPulse tem parceria com a Shopee para cerca de 80 a 100 mil vendedores ([Olhar Digital](https://olhardigital.com.br/2026/08/26/pro/plataforma-de-analytics-para-vendedores-do-mercado-livre-chega-a-shopee/)).
- Sem gatilho de data, sem diferenciação clara. Não vale a janela de anúncios.

Não completei uma sexta estratégia que passasse no filtro de 24 a 25/12 com evidência. Preferi 4 estratégias com evidência (E1 a E4), uma de janeiro (E5) e uma descartada com fundamento a encher a lista.

---

## 2. Ranking das estratégias

Notas de 1 a 5 (5 é melhor; "custo" 5 é o mais barato). São julgamentos meus.

| | Velocidade | Facilidade | Autonomia | Custo | Prob. 1ª venda 24–25/12 | Total |
|---|---|---|---|---|---|---|
| **E1 MEI 2027** | 5 | 5 | 4 | 5 | 4 | **23** |
| **E2 Motorista de app** | 5 | 5 | 4 | 5 | 3 | **22** |
| **E3 Contas de janeiro** | 5 | 5 | 4 | 5 | 2 | **21** |
| **E4 Diagnóstico local** | 2 | 3 | 5 | 4 | 1 | **15** |
| **E5 Sisu 2027** | 3 | 4 | 4 | 5 | 1 (fora da janela) | **17** |

## 3. O que lançar primeiro e as primeiras 48 horas

**Lançar primeiro: E1 (MEI 2027).** É a única com gatilho de notícia fresco, regra nova e datas concretas, e a que mais depende de conteúdo verificável que os agentes sabem montar.

**Noite de 21/12**
1. Criar e verificar conta na Kiwify (KYC). Esse é o item que decide se há venda amanhã.
2. Criar conta no Google Ads com cartão em nome do titular; não criar contas extras.
3. Agentes capturam no navegador os preços dos 5 concorrentes de E1 e dos 2 de E2, e os anúncios ativos nas palavras-alvo.
4. Agentes consultam Portal do Simples, Receita e decreto do salário mínimo e travam a fonte de cada regra.

**Terça 22/12**
1. Manhã: planilha E1 v1 e simulador. Revisão humana das fórmulas e das regras.
2. Tarde: landing, termos, privacidade e garantia de 7 dias; produto cadastrado na Kiwify.
3. Noite: campanha enviada para análise com teto de R$ 30 a 40 por dia.

**Quarta 23/12**
1. Campanha no ar (se aprovada); leitura de cliques às 12h e ajuste de negativas.
2. Posts do simulador em comunidades de MEI, respeitando regras de cada uma.
3. Começar E2 (planilha e calculadora) e subir landing à noite.

**Quinta 24/12 e sexta 25/12**
Remarketing, e-mails da isca e leitura. Critérios de parada já definidos em cada estratégia. Se o gasto chegar ao teto sem venda, pausar o pago e manter o orgânico.

## 4. O que eu não consegui verificar (e é decisivo)

- Preço dos concorrentes (todos).
- Volume de busca por palavra-chave no Brasil (precisa do Planejador do Google).
- Tempo de aprovação de conta na Kiwify, no Hotmart e no Google Ads.
- Taxa de conversão real de produto de baixo ticket neste público.
- Custo da API do Google Places (E4).
- Regras de Elo7, Shopee e Mercado Livre para produtos digitais (não pesquisei).
- Valor oficial do salário mínimo de 2027 (afeta o DAS).

Nada disso é aconselhamento jurídico, contábil ou tributário. Revise as regras do MEI com um contador antes de afirmar qualquer valor ao cliente.
