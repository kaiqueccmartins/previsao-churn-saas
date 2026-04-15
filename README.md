# XPTO Corp
Estudo prático de Data Analytics utilizando uma empresa fictíca XPTO Corp. O objetivo é prever o churn de clientes e gerar insights acionáveis sobre os principais fatores que influenciam essa saída.

## Contexto de Negócio
A empresa oferece 3 tipos de planos: basic, standard e premium. Os clientes acessam a plataforma via navegador e interagem com funcionalidades, suporte e e-mail. A meta da área de dados é prever o risco de churn (cancelamento) com base no comportamento e perfil do cliente.

## Variáveis disponíveis
- id_cliente, codigo_cliente, constante: identificadores & coluna constante
- idade (18 - 69 anos)
- tempo_de_contrato_mensal (1-59 meses)
- frequencia_uso_mensal (0-29 acessos/mês)
- ultimo_login_dias (0-59 dias desde o último acesso)
- suporte_chamados_abertos (número de chamados - Poisson média ~ 2)
- uso_funcionalidades_premium (proporção [0,1] de uso de recursos pagos)
- interacao_email_marketing (0-9 interações)
- plano (Basic | Standard | Premium)
- pagamento_em_dia (1 = sim / 0 = não)
- avaliacao_satisfacao (nota 1.0-5.0, simétrica em torno de 3.5)
- regiao (Sul | Sudeste | Centro-Oeste | Norte | Nordeste)
- tempo_total_login_horas (média ~ 50h/mês)
- navegador_usado (Chrome | Firefox | Safari | Edge)
- hora_ultimo_acesso (0-23)
- churn (0 ~ cliente ativo / 1 ~ cliente cancelou)

## EDA inicial
- Cerca de 80% dos clientes permaneceram ativos (churn ~ 0) e 20% cancelaram (churn ~ 1).
- Há um leve desequilíbrio de classes (4:1).
- As variáveis mostram amplitude razoável (nenhum viés extremo), mas pagamento_em_dia pode ser importante para churn. A distribuição exponencial de "tempo_total_login_horas" indica que há muitos usuários de "baixa_atividade" e poucos de "alta_atividade" (cauda longa).

## EDA Detalhada
- Nenhum missing -> parte do pré-processamento não exige imputação.
- Principais preditores univariados de churn:
    1. Não pagamento em dia (inadimplência)
    2. Maior número de dias sem login
    3. Baixa frequência de uso mensal
    4. Baixo uso de funcionalidades premium
    5. Avaliação de satisfação baixa
    6. Plano mais simples (basic) churna mais
- Variáveis removíveis: id_cliente e constante
- Multicolinearidade leve entre "tempo_total_login_horas" e "frequencia_uso_mensal" -> avaliar apenas a mais forte
- Categorias com pouco impacto (ex.: navegador) podem ser combinadas ou excluídas se não melhorarem o modelo
