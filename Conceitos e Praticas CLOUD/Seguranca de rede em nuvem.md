no modelos de nuvem as responsabilidades sao compartilhadas entre eles, o Provedor e o Cliente
## Provedor
quem cuida do Hardware, rede fisica, seguranca fisica (quem pode acessar o data center)
Seguranca fisica

## Cliente
A criptografia dos seus dados, quem acessa eles via o site, configuracoes de seguranca (NACL), Aplicacao

OBS: as responsabilidades variam de acordo com o modelo de servico 

## Defesa em profundidade 
definicao: aplicacao da defesa feita em camadas para dificultar o acesso
Camada 1, Borda(Edge):
	CDN com protecao DDOS (absorve o ataque na borda, antes de chegar na infra)
	DNS (traduz nomes IPS)
	WAF filtrando ataques na camada de aplicacao (inspecionando as requisicoes)
Camada 2, rede:
	VPC (controle de entrada e saida da rede da nuvem)
	Sub-redes publicas e privadas  
	NACLs (regra de negocio para barra um IP ou configuracao especifico, para firewall stateless)
	Security Groups com menor privilegio ( só permitir trafego especificadamente liberado, para firewall statefull)
Camada 3, Computacao:
	Instancias com IMDSv2 (protecao contra SSRF)
	Patching automatizado (correcoes de seguranca na SO)
	Hardening de sistema operacional ( desativar portas e acessos que nao estao sendo usados)
Camada 4, aplicacao
	Autentificacao
	validacao de entrada
	Gerenciamento seguro
Camada 5, Dados:
	Criptografia em repouso ( criptografia com os dados no armanezamento)
	Criptografia em transito (os dados em transito sao protegidos com TLS/HTTPS)
	Controle de a nivel de acesso registro (registro: logs para rastrear oque o usuario acessou)
	backups criptografados e imutaveis
## IAM
Principio de menor privelegio 
	iniciar sem permissoes
	revisar permissoes de forma regular
Service Control polices e GuardRail
	limitam as permicoes maximas possiveis em cada conta filha, independente das politicas IAM 
## Conectividade
Cria um "tunel" criptografado de ponta a ponta
ferramentas
	Direct Connect / ExpressRoute (nao usa internet, vai por uma fibra dedicada)
	VPN Site-to-Site
VPC e Endpoints e PrivateLink
	Permitem acesso a servicos AWS
	ferramentas
	Gateway Endpoints ( para S3, DynamoDB)
	Interface Endpoints (para AWS e outros servicos terceiros)
## Monitoramento e deteccao de Amaneas
VPC Flow Logs
	capturam informacoes sobre o trafego IP
AWS Cloud Trail
	Registra todas as chamadas de API
Amazon GuardDuty
	Servico que detecta ameacas
	Comunicação com IPs/domínios maliciosos conhecidos. 
	Mineração de criptomoedas em instâncias. 
	Acesso anômalo a dados (exfiltração potencial). 
	Tentativas de escalação de privilégios. 
	Uso de credenciais comprometidas.
Security Hub
	Console para ver as ferramentas de forma unificadas, podendo fazer benchmarks de compilance