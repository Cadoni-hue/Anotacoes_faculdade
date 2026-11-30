### Escabilidade e Elasticidade
escabillidade é a capacidade de crescer sem perder desempenho
	Tipos de escabilidade
	Vertical: aumenta a capacidade de uma instancia( Ram Cpu)
	Horizontal: adicionar mais instacias(maquinas), paralelas(containers)
elasticidade é ajustar recursos automaticamente
Ferramentas
	Auto Scaling Group(AWS)
	App Service Scale(Azure)
	Managed instance groups (GCP)
	load balancers, para administrar os dados
### Resiliencia
Capacidade de continuar operando mesmo com falhas
Padroes Arquiteturais
	Retries com backoff exponencial (tentaticas a partir de certo tempo)
	Circuits breakers (bloqueio de chamadas e servicos instaveis)
	Bulkheads (Isolamento de recursos)
	Failover automatico ( redireciona o servico para um secundario)
Ferramentas
	Istio
	AWS resilience HUB, Azure resiliency Toolkit, Google Cloud Operations Suite
### Tolerancia a Falhas e Disaster Recovery
Estrategias
	arquiteturas distribuidas
	Redundancia de dados e recursos
	Backups automaticos e testados
	replicacao sincrona e assincrona
Replicacao Sincrona
	Toda vez que um dado é gravado no servidor primario, a gravacao so e confimada quando escrita no secundario
	
Replicacao Assincrona
	O sevidor primario confirma a gravacao imediatamente sem esperar o secundario
RTO (recovey time Objetive): tempo maximo aceitavel para a recuperacao (dados, servicos, etc ...)
RPO (Recovery Point Objective): ponto de dados maximo que poder ser perdidos