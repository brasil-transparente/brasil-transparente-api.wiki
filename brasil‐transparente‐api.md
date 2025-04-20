# Wiki — brasil-transparente-api

Bem-vindo à Wiki do módulo **brasil-transparente-api**.  
Este módulo é responsável por **receber requisições da interface**, **consultar dados no banco de dados** e **retornar respostas para a interface**.  
> ❗ Importante: Este módulo é **exclusivamente de leitura**, sem operações de escrita.

---

## Estrutura Lógica

A lógica principal se inicia na classe `FinderController`, onde todos os endpoints REST estão definidos.

A estrutura de navegação dos dados segue a hierarquia padrão:

```
Poder → Ministério → Órgão → Unidade Gestora → Elemento de Despesa
```

Todos os elementos retornados possuem a mesma estrutura base:

```java
private Long id;
private String name;
private double totalValueSpent;
private double percentageOfTotal;
private int level;
```

- O campo `level` indica a qual nível da estrutura hierárquica o item pertence (ex: Poder, Ministério, etc).

---

## Endpoints

### 🔹 1. Obter todos os Poderes

```java
@GetMapping("/getPoderes")
public List<DisplayableElementDTO> getPoderList()
```
Retorna a lista de **todos os Poderes** e seus respectivos gastos.

---

### 🔹 2. Obter Ministérios por Poder

```java
@GetMapping("/getMinisterioByPoderId")
public List<DisplayableElementDTO> getMinisterioByPoderId(@RequestParam Long poderId)
```
Retorna **todos os “Ministérios”** de um Poder específico.  
> 🔎 Nota: Em outros poderes que não o Executivo, a estrutura “Ministério” é apenas um agrupamento lógico.

---

### 🔹 3. Obter Órgãos por Ministério

```java
@GetMapping("/getOrgaoByMinisterioId")
public List<DisplayableElementDTO> getOrgaoByMinisterioId(@RequestParam Long ministerioId)
```
Retorna os **Órgãos** relacionados a um Ministério.

---

### 🔹 4. Obter Unidades Gestoras por Órgão

```java
@GetMapping("/getUnidadeGestoraByOrgaoId")
public List<DisplayableElementDTO> getUnidadeGestoraByOrgaoId(@RequestParam Long orgaoId)
```
Retorna as **Unidades Gestoras** relacionadas a um Órgão.

---

### 🔹 5. Obter Elementos de Despesa por Unidade Gestora

```java
@GetMapping("/getElementoDespesaByUnidadeGestoraId")
public List<DisplayableElementDTO> getElementoDespesaByUnidadeGestoraId(@RequestParam Long unidadeGestoraId)
```
Retorna os **Elementos de Despesa** relacionados a uma Unidade Gestora.

---

### 🔹 6. Obter Resumo Simplificado de Despesas

```java
@GetMapping("/getSimplifiedReport")
public List<DespesaSimplicada> getSimplifiedReport()
```
Retorna o **Resumo dos Gastos**, utilizado na página inicial do site.  
> 🔸 Obs: Este endpoint retorna um tipo diferente (`DespesaSimplificada`).

---

### 🔹 7. Obter o Gasto Total Executado

```java
@GetMapping("/getGastoTotal")
public Double getGastoTotal()
```
Retorna a **soma de todos os gastos executados**, considerando todos os poderes.  
> Este dado aparece em **duas páginas** do site.

---

## Fluxo Interno

Todos os métodos seguem a seguinte cadeia de responsabilidade:

```
Controller → FinderService → Repository
```

- **Controller**: Exposição da API.
- **FinderService**: Contém a lógica de negócio.
- **Repository**: Interage diretamente com o banco de dados.

---

## Ordenação

Todos os dados retornados para a interface estão **ordenados do maior para o menor valor gasto**.  
Essa ordenação é feita automaticamente pela classe `OrdererService`.