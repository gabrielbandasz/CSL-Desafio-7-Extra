# 📦 Projeto de Programação Orientada a Objetos (PHP)

Este projeto contém a implementação de diversas classes em PHP com foco em **Programação Orientada a Objetos (POO)**, simulando situações reais como locação de veículos, pedidos em restaurante, login, fidelidade, vendas e consumo de energia.

---

## 📚 Classes Implementadas

---

### 🚗 Classe `LocadoraVeiculo` – Aluguel e KM Rodado

**Objetivo:**  
Calcular o custo de locação com base nas diárias e na quilometragem excedente.

**Atributos:**
- Modelo do carro  
- Valor da diária  
- KM inicial  
- KM final  

**Métodos:**
- `calcularDias($quantidade)`  
  Retorna o valor base (diárias × valor da diária)

- `calcularKmRodado()`  
  Retorna o total de KM percorrido

- `calcularCustoExtra($limiteGratis, $valorPorKm)`  
  Calcula custo adicional caso ultrapasse o limite gratuito

- `gerarFatura()`  
  Exibe:
  - Modelo do veículo  
  - Total de dias  
  - KM rodados  
  - Valor total  

---

### 🍔 Classe `PedidoRestaurante` – Conta e Divisão

**Objetivo:**  
Gerenciar consumo, taxas e divisão da conta.

**Atributos:**
- Valor total do consumo  
- Taxa de serviço (10%)  
- Número de pessoas  

**Métodos:**
- `adicionarCouvert($valor)`  
  Adiciona valor fixo ao consumo

- `calcularTaxaServico()`  
  Calcula 10% sobre o consumo (sem couvert)

- `totalComTaxas()`  
  Soma total: consumo + taxa + couvert

- `dividirConta()`  
  Retorna valor por pessoa

- `exibirConta()`  
  Mostra detalhamento completo

---

### 🔐 Classe `SistemaLogin` – Validação de Acesso

**Objetivo:**  
Simular autenticação com controle de tentativas.

**Atributos:**
- Usuário cadastrado  
- Senha cadastrada  
- Tentativas (inicia em 0)  

**Métodos:**
- `validarSenha($senhaInformada)`  
  Retorna:
  - `true` se correta  
  - `false` e incrementa tentativas se incorreta  

- `verificarBloqueio()`  
  Bloqueia após 3 tentativas

- `exibirStatus($usuarioInformado, $senhaInformada)`  
  Retorna:
  - "Autorizado"  
  - "Senha Incorreta"  
  - "Usuário Não Encontrado"  

---

### 🎁 Classe `ClubeFidelidade` – Pontuação e Resgate

**Objetivo:**  
Gerenciar pontos acumulados e resgates.

**Atributos:**
- Nome do cliente  
- Saldo de pontos  
- Valor da compra  

**Métodos:**
- `converterParaPontos()`  
  Converte: R$10 = 1 ponto  

- `verificarResgate($custoBrinde)`  
  Verifica se há pontos suficientes  

- `aplicarResgate($custoBrinde)`  
  Subtrai pontos do saldo  

- `extrato()`  
  Exibe saldo e equivalente em reais  
  *(1 ponto = R$ 0,50)*  

---

### 💰 Classe `DesempenhoVendas` – Comissões e Metas

**Objetivo:**  
Calcular salário final com base em vendas.

**Atributos:**
- Nome do vendedor  
- Salário base  
- Total de vendas  

**Métodos:**
- `calcularComissao()`  
  5% sobre vendas  

- `verificarMeta($meta)`  
  Bônus de R$ 500 se meta atingida  

- `getSalarioFinal($meta)`  
  Soma total: salário + comissão + bônus  

- `exibirContraCheque()`  
  Exibe:
  - Nome  
  - Total vendido  
  - Comissão  
  - Bônus  
  - Salário final  

---

### ⚡ Classe `MonitorEnergia` – Consumo e Bandeiras

**Objetivo:**  
Calcular valor da conta de luz com base no consumo.

**Atributos:**
- Leitura anterior (KWh)  
- Leitura atual (KWh)  
- Bandeira tarifária  

**Métodos:**
- `calcularConsumo()`  
  Diferença entre leituras  

- `definirTarifa()`  
  Valores:
  - Verde → R$ 0,50  
  - Amarela → R$ 0,65  
  - Vermelha → R$ 0,80  

- `calcularValorTotal()`  
  Consumo × tarifa  

- `exibirFatura()`  
  Exibe:
  - KWh consumidos  
  - Bandeira  
  - Valor total  

---

## 🧠 Conceitos Aplicados

- Programação Orientada a Objetos (POO)
- Encapsulamento
- Métodos e atributos
- Regras de negócio
- Estruturas condicionais (`if`, `switch`)
- Cálculos financeiros

---

## 🛠️ Dica de Implementação

No arquivo `index.php`, utilize um `<select>` para escolher a bandeira tarifária na classe `MonitorEnergia` e implemente um `switch` dentro do método `definirTarifa()`.

---
