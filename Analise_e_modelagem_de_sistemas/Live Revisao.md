Arquitetura de Dados
	[[Data Warehousing]] Mais completo
	Data Warehouse
		Dados estruturados
		Foco em relatorios e apoio a decisao
		EX: Tabelas
	Data Lake
		Dados estruturados ou nao
		Guarda dados em formato bruto, qualquer tipo de dado
		flexibilidade para analises avancadas
		EX: Todo tipos de arquivos
	Lakehouse
		Combinacao dos 2
		EX: Analise em tempo real 
	ETL 
		Transformacao antes de carregar
		extraia o arquivo no pc para depois poder trabalhar
	ELT
		Transforma depois de carregar
		ele carrega na nuvem os dados para depois poder trabalhar 

Big Data
	5s V
		Volume
			Quantidade de dados
		Velocidade
			Rapidez que ele chegam
		Variedade
			Diversidade de formato e fontes
		Veracidade
			Qualidade e confiabilidade
		Valor
			Utilidade do que é extraido
	Como funciona
		Ingestao ( coleta de dados com multiplas fontes)
		processamento ( limpeza de dados, escolhe os dados para a analise)
		Armazenamento (Lakes e Warehouses)
		Analise (Dashboards e Machine Learnig)

Mapeamento de Processos
	O mapeamento compara a situcao com o fluxo desejado 
	Como é hoje?
		Identificar o estado atual, etapas e gargalos
	Viabilidade 
		oque faz sentido mudar
		avaliar a possibilidades de automacao e integracao
	Como Deve ficar
		desenhar o fluxo dos dados, desde a entrada até a nuvem

Escabilidade
	Escabilidade (capacidade de crescer sem perder desempenho)
		Exemplo: comprar mais memoria
	Elasticidade (ajustar recursos automaticamente conforme a demanda)
		Exemplo: comprar mais maquinas para suportar a black friday
	Tipos de escabillidade
		ScaleUP (vertical): crescer adicionando mais CPU ou RAM
		ScaleOUT (horizontal): Crescer adicionando instancias 
	Resiliencia
		Continuar operando rapidamente apos uma falha
		Replicacao de Dados
			Sincrona ( garante consistencia imediata, mas gera latencia)
			Assincrona ( desempenho e rapidez, porem menor consistencia)
	RTO ( recovery Time Objective)
		Limite de tempo parado, quanto tempo pode ficar inativo
	RPO ( Recovery Point Objective)
		 limite de Perda de Dados, qual o ponto maximo de dados pode ser perdido


