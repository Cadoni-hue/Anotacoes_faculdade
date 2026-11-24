Assincrono
	acontece de forma de passo a passo
Sincrono
	acontece em tempo real, sem precisar esperar o outro
Filas
	Produtor (colocar informacao na fila)
	Fila (armazena as tarefas e manda para o consumidor)
	Consumidor (cara que pega a informacao)
	[[FILA.canvas]]
Monitorizacao e loggs
	oque é [[Monitoramento Logg e Observabilidade]]
	Rotacao de ficheiros 
		Cria diarios (log.2026-06-11)
	Stack Trace
		Debug com log
	Dashboards
		graficos para analise 
	niveis de loggs
		Info
			confirma o processo
		Warning
			algo inesperado porem o bot continua
		Error
			falha grave que impediu uma funcao
		Critical
			falha total do sistema
Resiliencia e Auto-Recuperacao
	Ato de defesa
	Padrao Retry
		quando der um erro ele refaz uma tentativa