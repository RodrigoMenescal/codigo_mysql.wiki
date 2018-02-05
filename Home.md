Welcome to the codigo_mysql wiki!

set @cw = null;
update empresa e 
set 
	idSituacao = (select
					case ifnull((select 
							 idSituacao 
						from base_raquel.empresa 
						where 
							cnpj = e.cnpj and anoAprovacao = e.ano limit 1), 0) when 0 
						  then (select 
							 idSituacao 
						from base_raquel.empresa 
						where 
							cnpj = e.cnpj
						order by 
							anoAprovacao 
						desc limit 1) else (select 
							 idSituacao 
						from base_raquel.empresa 
						where 
							cnpj = e.cnpj and anoAprovacao = e.ano 
						 limit 1) end as idSituacao),
     idModalidade = (select case ifnull((select @cw := idModalidade from base_raquel.empresa where cnpj = e.cnpj and anoAprovacao = e.ano limit 1), 0) 
                        when 0 then (select idModalidade from base_raquel.empresa where cnpj = e.cnpj order by anoAprovacao desc limit 1) 
                        else @cw end as idModalidade),
	
    idIncentivo = (select case ifnull((select @cw := idModalidade from base_raquel.empresa where cnpj = e.cnpj and anoAprovacao = e.ano limit 1), 0) 
                        when 0 then (select idModalidade from base_raquel.empresa where cnpj = e.cnpj order by anoAprovacao desc limit 1) 
                        else @cw end as idModalidade)