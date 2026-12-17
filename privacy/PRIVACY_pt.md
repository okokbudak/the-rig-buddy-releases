# The Rig Buddy – Política de Privacidade

Versão 1.0 · em vigor desde 18 de dezembro de 2026 · [English](../PRIVACY.md) · [Türkçe](PRIVACY_tr.md)

O The Rig Buddy é desenvolvido por Orhan Kökbudak ("nós"). Esta política explica o que a aplicação The Rig Buddy para Windows e a aplicação móvel fazem com os dados. O texto turco é o original; este e os restantes são traduções.

## Em resumo

- Não há contas, análise de utilização, publicidade nem rastreamento.
- **Não recebemos dados pessoais das aplicações.** Nada sobre si, o seu computador ou os seus jogos nos é enviado.
- Os seus dados ficam no seu próprio computador e nos dispositivos móveis que emparelha com ele na sua própria rede.
- A aplicação para Windows só se liga à internet para duas coisas: as suas atualizações (a partir do GitHub) e, enquanto ouve uma rádio na internet no jogo, o título da música dessa estação.

## O que fica no seu computador

A aplicação para Windows guarda no seu PC, em `%APPDATA%\The Rig Buddy`:

- **Definições:** as pastas dos jogos, a pasta dos mapas, o idioma, o tema, o arranque com o Windows, os botões do volante que escolheu.
- **Dispositivos emparelhados:** um identificador aleatório de cada dispositivo móvel emparelhado e quando foi emparelhado e visto pela última vez. Sem nome do dispositivo, número de telefone ou identificador de hardware.
- **Aceitação da licença:** a versão do contrato de licença que aceitou e quando.
- **Registo:** o que a aplicação fez, com os erros; inclui o endereço na rede local (como 192.168.1.20) de um dispositivo que pediu emparelhamento.
- **Mapas e caches** criados a partir do seu jogo instalado.

Para mostrar os seus dados no tablet, a aplicação **lê** os ficheiros do jogo e os seus jogos guardados (nome do perfil, empresa, dinheiro, camião, reboques, trabalhos e semelhantes). Nunca os altera nem os envia para lado nenhum, exceto para os dispositivos que emparelhou.

## O que fica no seu dispositivo móvel

A aplicação móvel guarda o endereço do PC, o seu identificador aleatório de dispositivo, as suas definições (idioma, tema, unidades, preferência de rota, ordem do menu), a versão da licença que aceitou e quando, e os mapas que transferiu do seu PC. A própria aplicação não se liga à internet: os mapas e os dados vêm do seu PC. Pede apenas as permissões de rede de que precisa para chegar ao seu PC na rede local.

## A sua rede local

Enquanto está em execução, a aplicação para Windows responde na sua rede local: nas portas TCP 62840 e 62843 e na porta UDP 62846, onde indica o nome do PC a uma aplicação móvel que o procure. Um novo dispositivo móvel só a pode usar depois de o permitir na aplicação para Windows. Os dados entre o seu PC e os dispositivos emparelhados circulam **apenas na sua rede local e não são cifrados**; por isso, utilize o The Rig Buddy apenas em redes em que confia, como a sua rede doméstica, e não reencaminhe estas portas para a internet. Pode remover todos os emparelhamentos na aplicação para Windows a qualquer momento.

## O que vai para a internet e quem o vê

- **Atualizações.** A aplicação para Windows verifica no GitHub se há uma nova versão e transfere-a a partir daí. A GitHub, Inc. vê o seu endereço IP e dados técnicos do pedido (como o user agent da aplicação), nos termos da [Declaração de Privacidade do GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). O mesmo acontece quando abre a página de transferência.
- **Títulos de músicas da rádio.** Quando ouve uma estação de rádio na internet no jogo, a aplicação para Windows liga-se à emissão dessa estação para ler a música que está a tocar. A estação (escolhida por si no jogo) vê o seu endereço IP, segundo a sua própria política.

Não vemos nem recebemos nada disto.

## Fundamento jurídico e os seus direitos

Como não recebemos dados pessoais das aplicações, quando as utiliza não tratamos os seus dados pessoais como responsável pelo tratamento nos termos da Lei turca n.º 6698 de Proteção de Dados Pessoais (KVKK) ou do Regulamento Geral sobre a Proteção de Dados (RGPD); os dados acima são tratados nos seus próprios dispositivos, sob o seu controlo. O GitHub e as estações de rádio tratam os dados que veem como responsáveis independentes.

Se nos contactar (por exemplo, através de uma issue na página de transferência), vemos o que escreve e a sua conta do GitHub, e usamos isso apenas para lhe responder. Não publique dados pessoais numa issue pública. Pode perguntar-nos o que temos sobre si, pedir a retificação ou o apagamento e apresentar queixa à sua autoridade de proteção de dados.

## Apagar os seus dados

- **Windows:** desinstale o The Rig Buddy e depois apague a pasta `%APPDATA%\The Rig Buddy`. Na aplicação, "Esquecer pareamentos" remove todos os dispositivos emparelhados.
- **Móvel:** desinstale a aplicação ou limpe o armazenamento dela nas definições do Android.

## Crianças

O The Rig Buddy é uma ferramenta para jogos de simulação de camiões e não se destina a crianças. Não recolhe dados de ninguém.

## Alterações

Se esta política mudar, a versão e a data mudam aqui e a alteração é descrita na página de transferência.

## Contacto

Através da página de transferência: <https://github.com/okokbudak/the-rig-buddy-releases> (Issues).
