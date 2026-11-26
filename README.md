# monitor_motores_python
 
 # MONITORAMENTO DE MOTORES 

# Nossos serviços prestados: 

 1. Total De Moteres 
 2. Temperatura Média 
 3. Corrente Média
 4. Potência Média 
 5. Motores Mais Quentes 
 
## AVALIMOS AQUI OS SEGUNTES ASPECOTOS DO MOTOR:
 -  Status
 - ID / Seto
 - Temperatura
 - Corrente 
 - Vibração
 - Rotação
 - Potência
 - Alertas Detectados 
 


## Aqui temos exemplos de como o monitoramento acontece:

 Status | ID / Setor | Temperatura | Corrente | Vibração | Rotação | Potência | Alertas Detectados
 :--- | :---: | :---: | :---: | :---: | :---: | :---: | ---:
 NORMAL | MTR-01 Estamparia | 68.4 °C | 14.2 A | 2.1 mm/s |1750RPM | 7.5 kW | Nenhuma ocorrência
 CRÍTICO | MTR-02 Usinagem | 84.7 °C | 19.3 A | 5.2 mm/s | 1690RPM | 11.0 kW | • Superaquecimento (84.7 °C)• Sobrecorrente (19.3 A)
 ATENÇÃO | MTR-03 Bobinagem | 76.2 °C | 17.8 A | 4.7 mm/s | 1520RPM | 5.5 kW | • Vibração elevada (4.7 mm/s)
 NORMAL | MTR-04 Pintura | 61.0 °C | 11.5 A | 1.8 mm/s | 1780RPM | 7.5 kW | Nenhuma ocorrência
 

🛑  Parada Imediata (CRÍTICO)

> Motores com 2 ou mais parâmetros fora do limite operacional:
_['MTR-02'] — Usinagem (3 ocorrências)_

⚠️ Inspeção Programada (ATENÇÃO)

> Motores com 1 parâmetro fora do limite operacional:
_['MTR-03'] — Bobinagem (1 ocorrência)_

✅ Operação Estável (NORMAL)

> Motores operando dentro de todos os limites:
_['MTR-01', 'MTR-04']_

