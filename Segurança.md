# Segurança e Verificação — REBELDE ($RBD) 🛡️

A segurança dos detentores de **REBELDE ($RBD)** e a transparência do código são pilares fundamentais deste projeto. Este documento detalha as medidas implementadas no contrato inteligente e o status da sua verificação na blockchain.

---

## 1. Verificação do Contrato
O contrato inteligente da **$RBD** está publicado e verificado na **BNB Smart Chain (BSC)**. Isso garante que o código-fonte legível por humanos corresponde exatamente ao bytecode em execução na blockchain, permitindo auditoria pública por qualquer pessoa.

- **Endereço do Contrato:** `0x09fe4c3C8c82DD03aD8166B456d1f573EAb894F6`
- **Status no BscScan:** ✅ Verificado (Bytecode e ABI correspondentes)
- **Auditoria Pública:** [BscScan — Código do Contrato](https://bscscan.com/address/0x09fe4c3C8c82DD03aD8166B456d1f573EAb894F6#code)

---

## 2. Recursos de Segurança do Código
O contrato segue o padrão **BEP-20**, com regras fixas (*hardcoded*) e verificáveis on-chain:

- **Sem Emissão de Novos Tokens (No Minting):** O contrato não possui função `mint()`. É tecnicamente impossível criar novos tokens; a oferta máxima permanece fixa.
- **Sem Taxas Ocultas (0% Tax):** Não existem taxas embutidas no código para compras, vendas ou transferências — o usuário paga apenas o gás padrão da rede BSC.
- **Queima Inicial (Initial Burn):** Logo após o deploy, **2.000.000 RBD** foram enviados permanentemente ao endereço nulo (`0x000...000`), reduzindo a oferta circulante para **7.000.000 RBD**.
- **Propriedade Renunciada (`renounceOwnership`):** O controle administrativo do contrato foi definitivamente renunciado, garantindo a imutabilidade das regras on-chain.
- **Liquidez Queimada:** Os tokens de liquidez (LP) da pool inicial na PancakeSwap V2 foram queimados.

---

## 3. Relato de Vulnerabilidades
Embora o contrato seja uma implementação direta e enxuta do padrão BEP-20, tratamos a segurança com prioridade. Caso identifique qualquer comportamento inesperado ou possível vulnerabilidade:

1. Não explore a falha de forma maliciosa.
2. Abra uma **Issue** neste repositório do GitHub descrevendo o ocorrido, ou entre em contato diretamente com o fundador pelos canais oficiais abaixo:
   - **Fundador:** Emerson Michel Coelho e Silva
   - **E-mail Oficial:** rbdsuporte@gmail.com
   - **LinkedIn:** [Emerson Michel Coelho e Silva](https://www.linkedin.com/in/emerson-silva-ba4888453/)
   - **Canais Oficiais:** [Linktree REBELDE ($RBD)](https://linktr.ee/Rebelde.Rbd)

---

## 4. Auditorias de Terceiros
A comunidade e empresas independentes de segurança são incentivadas a auditar o código-fonte aberto do contrato. Quaisquer relatórios futuros serão publicados e vinculados nesta seção.