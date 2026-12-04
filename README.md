# 🛠️ IT Infrastructure & Governance Lab

Laboratório prático de **Infraestrutura de TI, Redes, Administração Linux/Windows, ITSM e Governança de Fornecedores/Contratos**, desenvolvido para simular rotinas reais de operação corporativa, triagem de incidentes, controle de SLAs e auditoria administrativa/financeira de TI.

---

## 🎯 Objetivo do Projeto
Demonstrar na prática a aplicação de fundamentos técnicos e processos de governança utilizados em ambientes corporativos multi-unidade, cobrindo:
- **Diagnóstico e Troubleshooting de Redes e Sistemas:** Testes de conectividade, DNS, portas, permissões, serviços Linux e automação de rotinas.
- **Gestão de Serviços de TI (ITSM):** Classificação entre Incidentes, Problemas, Requisições e Mudanças (GMUD), priorização por matriz de Impacto × Urgência e acompanhamento de chamados.
- **Governança de Fornecedores, Contratos e NFs:** Controle de cumprimento de SLAs, monitoramento de vigência contratual e conferência financeira de faturas/glosas.

---

## 🏢 Cenário Simulado: Rede SulMercado S.A.
Todo o laboratório baseia-se na operação de uma rede varejista fictícia no Rio Grande do Sul, onde atuo no papel de **Analista de Infraestrutura & Governança de TI Júnior**:

### Unidades Operacionais
1. **Matriz Corporativa (Porto Alegre — Bairro Rio Branco):** Administração, Diretoria, TI Interna, Financeiro e Data Center local (sala-cofre com servidores de aplicação e virtualização).
2. **Loja 01 — Flagship (Porto Alegre — Bairro Floresta):** Frente de caixa (PDVs), balanças, Wi-Fi corporativo/clientes, impressoras multifuncionais e link redundante.
3. **Centro de Distribuição (Viamão — RS):** Coletores de dados Wi-Fi, servidores locais de estoque/WMS, impressoras térmicas e nobreaks industriais.

---

## 🌐 Topologia de Rede e Endereçamento IP

| Unidade / Segmento | VLAN | Sub-rede (CIDR) | Gateway Padrão | Serviços / Equipamentos Principais |
| :--- | :---: | :--- | :--- | :--- |
| **Matriz — Servidores / Infra** | VLAN 10 | `10.10.10.0/24` | `10.10.10.1` | AD/DNS (`10.10.10.10`), ERP Local (`10.10.10.20`), Monitoramento Zabbix (`10.10.10.30`) |
| **Matriz — Estações Corporativas** | VLAN 20 | `10.10.20.0/24` | `10.10.20.1` | Desktops/Notebooks (Windows/Linux), Impressoras de rede (`10.10.20.200–210`) |
| **Loja 01 (Floresta) — Operação** | VLAN 30 | `10.20.30.0/24` | `10.20.30.1` | PDVs (`10.20.30.50–80`), Multifuncional Gerência (`10.20.30.201`), Link VPN Matriz |
| **CD (Viamão) — Logística** | VLAN 40 | `10.30.40.0/24` | `10.30.40.1` | Coletores Wi-Fi, Servidor WMS (`10.30.40.15`), Impressoras Térmicas (`10.30.40.205`) |
| **Rede Visitantes / Isolada** | VLAN 99 | `192.168.99.0/24` | `192.168.99.1` | Wi-Fi público/visitantes (isolado sem acesso às VLANs `10.x.x.x`) |

### Conectividade Híbrida e Nuvem
- **Link Principal (Matriz):** Fibra dedicada 1 Gbps (`NetSul Telecomunicações`) com túnel VPN Site-to-Site para filiais.
- **Link Backup (Matriz e Lojas):** Fibra/5G corporativo 300 Mbps com failover automático.
- **Serviços em Nuvem:** Microsoft 365 (Exchange Online, SharePoint, OneDrive) e armazenamento de backups offsite em bucket S3.

---

## 🤝 Catálogo de Fornecedores e Contratos Gerenciados

| Fornecedor | Serviço Prestado | Contrato | Valor Mensal | Vigência | SLA Acordado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NetSul Telecomunicações** | Links dedicados MPLS/VPN entre Matriz, Loja 01 e CD | `CT-2026-014` | R$ 4.800,00 | 01/02/2026 a 31/01/2027 | Atendimento em 30 min / Resolução em 2h (P1) |
| **PrintTech Soluções MPS** | Outsourcing de impressão (multifuncionais e térmicas) | `CT-2025-089` | R$ 3.250,00 | 15/01/2025 a 14/01/2027 | 4h na Capital (P2) / 8h Região Metropolitana (P3) |
| **PowerGuard Energia** | Manutenção preventiva e baterias de nobreaks | `CT-2026-032` | R$ 1.900,00 | 01/05/2026 a 30/04/2027 | Atendimento emergencial em até 2h (P1) |
| **CloudOps Infra & Segurança** | Suporte N3 servidores Linux/Windows, firewall e monitoramento | `CT-2026-041` | R$ 6.500,00 | 01/03/2026 a 28/02/2027 | 1h (P1) / 4h (P2) / 24h requisições (P4) |

---

## 📂 Estrutura do Repositório

- [`01-redes-e-sistemas/`](./01-redes-e-sistemas) — Guias de troubleshooting de rede, administração Linux, permissões, logs e rotina de backup automatizado.
- [`02-itsm-e-triagem/`](./02-itsm-e-triagem) — Matriz de classificação de chamados (ITSM), regras de SLA e 8 cenários práticos de atendimento e escalonamento.
- [`03-governanca-e-contratos/`](./03-governanca-e-contratos) — Planilha automatizada de controle de SLAs, vigência contratual e auditoria de Notas Fiscais.

---

## 👤 Autor
**Thomas Albeche** — Técnico em Informática (Fundatec) | GitHub: [@Thom-alb](https://github.com/Thom-alb)
