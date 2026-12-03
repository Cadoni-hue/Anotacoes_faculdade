## DevOps
Cultura:
	unificacao de duas equipes para colaborar responsabilidades e transparencia, para conseguir entregar um servico com mais excelencia
### pilares
CALMS
C = Culture
	colaboracao, confianca e responsabilidade compartilhada
A = Automacao
	automatizar tudo que é possivel
L = Lean
	Eliminar desperdicios
M = meansumerent
	Medir tudo, decisoes baseadas em dados
S = sharing
	Transparencia entre as equipes

## CI/CD 
CI (integracao continua)
Pratica de integracao continua no repositorio principal frequentemente
Com verificacao integrada por uma build automatizada e suite de testes

CD (entrega continua)
Todo commit que passa pelo pipeline vai direto para producao

estagios Pipeline
Source
	Trigger por commit 
Build
	compilacao, geracao de artefatos
Unit Test
	testes unitarios isolados
SAST
	analise estatica de seguranca
integration test
	Testes com dependencias reais
Container SCAN
	CVEs na imagem docker
Deploy Staging
	deploy em ambiente de pre-producao
E2E/performance
	Testes end-to-end e carga
Approval
	aprovacao humana(se nao for CD)
deploy Production
	deploy com canary/blue-green
Post-deploy
	smokes tests prod

























