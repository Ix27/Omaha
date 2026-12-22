# Omaha

App Android para acompanhar investimentos na B3 e nos EUA, com técnicas de análise criadas a partir do **estudo de caso de Warren Buffett**.

**[Baixar o APK mais recente](https://github.com/Ix27/Omaha/releases/latest)** · Android 8.0 ou mais novo

> **Aviso:** conteúdo educativo. Os sinais do app são calculados por regras e não são recomendação de investimento. As cotações vêm do Yahoo Finance e podem ter cerca de 15 minutos de atraso: confira o preço na corretora antes de enviar uma ordem. O Omaha não envia ordens.

## O que faz

- **Carteira:** patrimônio, caixa, preço médio e lucro realizado. Mostra a cotação e o atraso dela ao registrar uma compra ou venda.
- **Extratos da B3:** você entra na Área do Investidor por um navegador dentro do app, baixa os extratos em Excel e o Omaha atualiza a carteira depois da sua conferência. Ordens registradas no app ficam como *pendentes* até aparecerem no extrato.
- **O que fazer agora:** sinais por perfil (conservador, moderado, arrojado) que combinam preço em baixa ou em alta com a qualidade da empresa.
- **Técnicas:** Buffett Clássico, Fosso Tropical, Renda com Fosso, Qualidade a Preço Justo, Bituca de Cigarro e Checklist Buy and Hold, além de um assistente para montar a sua.
- **Análise:** gráficos, indicadores técnicos e fundamentalistas, dividendos e preço justo (fluxo de caixa descontado, Graham, Bazin e Gordon).
- **Comunidade:** converse sobre ativos e temas usando só um apelido, sem e-mail nem senha.
- **Ferramentas:** rankings, comparador, notícias, carteiras de gurus (13F da SEC), cripto, agenda e calculadoras.
- **IA (opcional):** conversa e relatórios com o Gemini, usando a sua própria chave.

## Instalar

1. Baixe o arquivo `.apk` em [Releases](https://github.com/Ix27/Omaha/releases/latest).
2. Abra o arquivo no Android e permita a instalação por essa fonte quando ele pedir.

Se você instalou uma versão anterior à 2.3.0, desinstale-a primeiro: a assinatura do app mudou. Desinstalar apaga a carteira registrada no app.

## Atualizações

O Omaha procura versões novas aqui no GitHub e confere cada arquivo antes de instalar. Na primeira atualização, o Android pede sua permissão. Depois disso, no Android 12 ou mais novo, ele pode se atualizar sozinho; do 8 ao 11, o sistema pede uma confirmação. O Google Play Protect também pode pedir para verificar uma versão que ainda não conhece. Para desligar: Ajustes → Atualizar sozinho.

## Privacidade

- A carteira fica no aparelho e entra no backup do Android, se ele estiver ativado. Não há conta do Omaha.
- O app exibe um banner do Google AdMob no rodapé. O Google coleta dados do aparelho para isso, como o identificador de publicidade, o endereço IP e a interação com os anúncios. O Omaha não envia ao AdMob a carteira nem os extratos.
- Se você entrar na comunidade, o apelido e o que você publicar ficam no Firebase, do Google, visíveis para os participantes. Não publique dados pessoais.
- O login da B3 é digitado direto no site oficial. O app não lê nem guarda a senha.
- Os extratos são lidos no aparelho.
- O app consulta serviços externos (Yahoo Finance, Banco Central, SEC, GitHub, Google Notícias e portais) com os ativos ou termos que você pesquisa. Se você configurar a IA, o contexto da carteira é enviado ao Gemini.

## Limites

- A B3 não oferece API aberta para pessoa física, então não há sincronização automática em segundo plano. Os negócios costumam aparecer na B3 no dia útil seguinte.
- O saldo em dinheiro da corretora não vem nos extratos.

Este repositório distribui só o aplicativo; o código não é público.

Projeto independente, sem vínculo com B3, Berkshire Hathaway, Yahoo, Google ou os demais serviços citados.
