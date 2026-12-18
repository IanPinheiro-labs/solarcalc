# SolarCalc ☀️

Sua conta de luz está cara? O SolarCalc calcula quantas placas solares sua casa precisa e gera um orçamento estimado — e para o campo, orça uma **bomba solar para poço artesiano**.

Sou o Ian Pinheiro e estou aprendendo a criar soluções com IA para problemas reais. Este caso nasceu de uma ideia: a pessoa diz quanto gasta de energia, e a calculadora mostra o caminho para sanar aquela conta cara.

> **Aviso honesto:** tudo aqui é inspiração e estudo para tentar resolver problemas reais. Não é um aplicativo terminado, não é uma solução pronta e **nada está à venda**. O link é gratuito para testar e opinar.

## Dois modos
- **Casa:** consumo mensal (ou CEP) → potência (kWp), número de placas, área de telhado, orçamento estimado com instalação, economia mensal e payback
- **Bomba solar rural:** profundidade do poço, desnível e litros/dia → potência da bomba (cv), placas e orçamento estimado

O resultado vira um resumo pronto para enviar a uma empresa instaladora no WhatsApp. Empresas podem usar o modo instaladora com nome e WhatsApp próprios.

## O que mudou em 18/12/2026
- **Conta aberta:** o resultado agora mostra o painel "Como cheguei nesses números", com cada passo do cálculo usando os números da própria pessoa — consumo, sol pleno, potência, placas, geração e a economia explicada em linguagem simples (custo de disponibilidade e Fio B). Vale para os dois modos: casa e bomba solar.
- **Visão de 12 meses (modo Casa):** a economia acumulada mês a mês, com o total do primeiro ano e o mês em que o investimento se paga — usando a mesma economia média mensal do cálculo, sem inventar sazonalidade.
- Nenhuma fórmula mudou: os exemplos conferidos abaixo continuam valendo, número por número.

## Testar
- **Testar grátis:** https://muse.ai/s/solarcalc-kn71omxzjrxtxi/WgXp4juS2e-VdtrgjVF2-IrUAcCg827wDMGjTMN5SRI (também no link da bio do [@usa.developer](https://www.instagram.com/usa.developer/))
- Estado em 18/12/2026: a versão com a conta aberta e a visão de 12 meses está pronta e verificada (testes abaixo conferidos na página); o link público passa a servi-la assim que a republicação for aprovada — a URL não muda.

Exemplos conferidos contra o código (17/12/2026):

- **Casa:** 400 kWh/mês, tarifa de R$ 0,90/kWh, meta de 100% e sol pleno médio de 5,2 h/dia → potência necessária de 3,21 kWp → **6 placas de 550 W (3,30 kWp)**, geração estimada de ~412 kWh/mês, orçamento estimado de **R$ 13.860 a R$ 18.810**, economia de **~R$ 284/mês** e payback de **~4,1 a 5,5 anos**. A economia já desconta o custo de disponibilidade (~50 kWh que continuam sendo pagos) e o Fio B de forma simplificada — por isso ela é menor que "geração × tarifa". Na visão de 12 meses desse exemplo: **~R$ 3.402 economizados no primeiro ano**, com o investimento se pagando entre o mês 49 e o mês 67 (pelo meio da faixa, no mês 58).
- **Bomba solar:** poço de 60 m + desnível de 10 m e 15.000 L/dia → altura total de 77 m, vazão de 3,0 m³/h → **bomba de 3 cv e 6 placas**, total estimado de **R$ 10.547 a R$ 15.214**.

São faixas de estimativa, nunca um preço fechado.

## Arquivos
- `prototipo.html` — protótipo original

> Valores são estimativas de mercado (2026). O preço final depende de visita técnica, equipamentos e homologação.

## Como funciona (para quem está avaliando)
- **Problema real:** conta de luz cara e a pessoa sem saber quantas placas precisa nem quanto custaria; no campo, poço artesiano sem bomba.
- **Método:** potência (kWp) = consumo ÷ (horas de sol pleno × 30 × eficiência de 0,8), com o sol pleno vindo da UF (CEP) de uma tabela interna por estado; placas de 550 W arredondadas para cima; orçamento por faixa de mercado (R$ 4.200–5.700/kWp instalado); economia = geração aproveitada (descontado o custo de disponibilidade de ~50 kWh) × tarifa × 0,9 (Fio B simplificado); payback = orçamento ÷ economia anual. Modo bomba solar: altura manométrica (poço + desnível, +10% de perdas) e vazão diária definem a potência (cv), e as placas cobrem a bomba com margem de 25%.
- **O que eu fiz:** as duas calculadoras (casa e bomba rural), o preenchimento automático por CEP, o modo empresa instaladora e o resumo pronto para WhatsApp. Em 18/12/2026, adicionei a conta aberta ("Como cheguei nesses números") e a visão de 12 meses de economia acumulada, sem mudar nenhuma fórmula — os exemplos acima foram reconferidos número por número depois da mudança.
- **O que aprendi:** a trabalhar com faixas de estimativa honestas (nunca um preço fechado inventado), a deixar claro o que só a visita técnica confirma e que mostrar a conta aberta, com as premissas ao lado do resultado, é o que faz a pessoa confiar no número.
- **Tecnologias:** HTML/CSS/JavaScript com ViaCEP na versão publicada; melhoria contínua em rotação diária com as outras soluções.
