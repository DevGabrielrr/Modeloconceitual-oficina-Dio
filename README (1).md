# Esquema Conceitual — Oficina Mecânica (Ordens de Serviço)

Sistema de **controle e gerenciamento de execução de Ordens de Serviço (OS)** em uma oficina mecânica, modelado em **EER/ER**.

Cobre os pontos da narrativa:
- Clientes levam veículos para **conserto** ou **revisões**.
- Cada veículo em OS é **designado a uma equipe de mecânicos** (a mesma equipe **avalia e executa**).
- A OS tem **nº, data de emissão, status, data prevista de conclusão e valor total**.
- **Serviços** da OS referenciam uma **tabela de referência de mão‑de‑obra** para cálculo.
- **Peças** também compõem a OS.
- O cliente **autoriza** a execução dos serviços.

> Este README renderiza os diagramas **Mermaid** automaticamente no GitHub. Para ver localmente, abra `diagrams/index.html` no navegador.

---

## 1) Diagramas

### 1.1 Diagrama Entidade‑Relacionamento (Domínio)

```mermaid
erDiagram
CLIENTE {
  UUID id PK
  string nome
  string documento
  string telefone
  string email
}

VEICULO {
  UUID id PK
  UUID clienteId FK
  string placa
  string marca
  string modelo
  integer ano
  string chassi
}

EQUIPE {
  UUID id PK
  string nome
  string observacao
}

ESPECIALIDADE {
  UUID id PK
  string nome
  string descricao
}

MECANICO {
  UUID id PK
  string codigo
  string nome
  string endereco
  UUID especialidadeId FK
}

EQUIPE_MECANICO {
  UUID equipeId PK,FK
  UUID mecanicoId PK,FK
  date dataEntrada
  date dataSaida
}

ORDEM_SERVICO {
  UUID id PK
  string numero UNIQUE
  UUID veiculoId FK
  UUID clienteId FK
  UUID equipeId FK
  datetime dataEmissao
  datetime dataPrevistaConclusao
  datetime dataAutorizacao
  string status  // Aberta, AguardandoAutorizacao, EmExecucao, Concluida, Faturada, Cancelada
  decimal valorMaoDeObra
  decimal valorPecas
  decimal valorDescontos
  decimal valorTotal
}

SERVICO_REFERENCIA {
  UUID id PK
  string codigo
  string descricao
  string unidade // HORA ou SERVICO
  decimal precoReferencia
}

OS_SERVICO {
  UUID id PK
  UUID osId FK
  UUID servicoReferenciaId FK
  decimal quantidade
  decimal valorUnitario
  decimal valorTotal
  boolean autorizado
}

PECA {
  UUID id PK
  string codigo
  string descricao
  decimal precoUnitario
}

OS_PECA {
  UUID id PK
  UUID osId FK
  UUID pecaId FK
  decimal quantidade
  decimal valorUnitario
  decimal valorTotal
}

CLIENTE ||--o{ VEICULO : possui
CLIENTE ||--o{ ORDEM_SERVICO : abre
VEICULO ||--o{ ORDEM_SERVICO : "é alvo de"

EQUIPE ||--o{ ORDEM_SERVICO : "designada_para"
EQUIPE ||--o{ EQUIPE_MECANICO : tem
MECANICO ||--o{ EQUIPE_MECANICO : compoe
MECANICO }o--|| ESPECIALIDADE : "tem"

ORDEM_SERVICO ||--o{ OS_SERVICO : contem
OS_SERVICO }o--|| SERVICO_REFERENCIA : "ref"

ORDEM_SERVICO ||--o{ OS_PECA : contem
OS_PECA }o--|| PECA : "ref"
```

---

## 2) Regras & Decisões de Modelagem

1. **Designação por equipe (narrativa):** Cada OS é atribuída a **uma EQUIPE** (que **avalia e executa**). Os membros da equipe são modelados via **EQUIPE_MECANICO** (N:N).  
2. **Autorização do cliente:** Campo `ORDEM_SERVICO.dataAutorizacao` + flag `OS_SERVICO.autorizado` permitem autorizar por OS ou granular por serviço.  
3. **Cálculo de valores:**  
   - **Mão‑de‑obra:** `OS_SERVICO` referencia `SERVICO_REFERENCIA` (tabela base). `valorUnitario` pode **herdar** de `precoReferencia` e ser ajustado; `valorTotal = quantidade * valorUnitario`.  
   - **Peças:** `OS_PECA.valorTotal = quantidade * valorUnitario`.  
   - **Totais da OS** são **fotografados** na OS (evita divergências históricas).  
4. **Status da OS:** {`Aberta`,`AguardandoAutorizacao`,`EmExecucao`,`Concluida`,`Faturada`,`Cancelada`}.  
5. **Cliente/Veículo:** Um `CLIENTE` possui **0..N** `VEICULO`. A OS referencia **VEICULO** e o **CLIENTE** proprietário para facilitar relatórios.  
6. **Especialidade de mecânicos:** `MECANICO` → `ESPECIALIDADE` (N:1) armazenando a área (elétrica, motor, suspensão, etc.).  
7. **Chaves naturais úteis:** `ORDEM_SERVICO.numero`, `VEICULO.placa`, `PECA.codigo`, `SERVICO_REFERENCIA.codigo`. Mantemos **UUID** como PK conceitual para evitar colisões e facilitar integrações.

---

## 3) Assunções (não explicitadas na narrativa)

- **Documento do Cliente:** pode ser CPF/CNPJ; mantido genérico (`documento`).  
- **Endereço do mecânico:** pedido na narrativa; guardado como texto único (`endereco`).  
- **Equipe dinâmica:** mecânicos podem **entrar/sair** da equipe (datas em `EQUIPE_MECANICO`).  
- **Unidade de serviço:** suportamos `HORA` ou `SERVICO` na tabela de referência para atender precificação por hora ou por pacote.  
- **Valores na OS:** armazenados **no item** (peça/serviço) para preservar o histórico mesmo que tabelas de referência mudem.

---

## 4) Estrutura sugerida do repositório

```
.
├─ README.md
├─ diagrams/
│  ├─ er-oficina.mmd
│  └─ index.html
└─ docs/
   └─ regras-complementares.md
```

---

## 5) Próximos passos (opcional)

- Gerar DDL lógico (MySQL/PostgreSQL) a partir do conceitual.  
- Adicionar entidades de **faturamento** (NFSe, recebíveis) e **agendamento** (ordens futuras) se necessário ao escopo.
