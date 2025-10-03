# Regras Complementares

- **Equipe única por OS** (narrativa). Membros da equipe variam ao longo do tempo (controle em `EQUIPE_MECANICO`).  
- **Autorização**: por OS (`dataAutorizacao`) e por serviço (`OS_SERVICO.autorizado`).  
- **Cálculo de totais**: itens armazenam valores unitários e totais para preservar histórico; OS mantém agregados.  
- **Chaves naturais**: `numero` (OS), `placa` (veículo), `codigo` (peça/serviço).  
- **Status OS**: Aberta, AguardandoAutorizacao, EmExecucao, Concluida, Faturada, Cancelada.
