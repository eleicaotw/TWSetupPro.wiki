Os grupos dinâmicos permitem classificar automaticamente as aldeias com base em filtros e condições específicas.
Abaixo estão os 22 grupos utilizados neste modelo, com suas descrições e finalidade tática:


### ⛔ Ataque a Caminho ⛔
> - **Descrição:** Aldeias que já possuem ataques enviados, útil para acompanhamento e controle de movimentações.
> - 🏷️ **Filtro do Grupo Dinâmico – ⛔ Ataque a Caminho ⛔**

```yaml
✅ Ataque a caminho: Tem ataque(s) a caminho >> ≥ 1  
✅ Grupo manual: Faz parte de ⚔️ Ataque ⚔️
```

> - 🔗 **Combinação de Filtros**  
✅ **Há combinação de filtros.**  
Somente **aldeias do grupo ⚔️ Ataque ⚔️** que já tenham **ataques ativos a caminho** serão incluídas.
### ❌ Sem Grupo ❌
> - **Descrição:** Aldeias que não pertencem a nenhum grupo manual principal, para triagem.
> - 🏷️ **Filtro do Grupo Dinâmico – ❌ Sem Grupo ❌**

```yaml
✅ Grupo manual: Não faz parte de ⚔️ Ataque ⚔️  
✅ Grupo manual: Não faz parte de 🛡️ Defesa 🛡️  
✅ Grupo manual: Não faz parte de ⛪ Igreja 🙏  
✅ Grupo manual: Não faz parte de 🗼 Torre 🗼
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Aldeias fora de qualquer grupo principal, servindo para **revisão ou reclassificação**.

---

### ⚡ Nobre ⚡
> - **Descrição:** Aldeias que possuem entre 1 a 3 nobres disponíveis.
> - 🏷️ **Filtro do Grupo Dinâmico – ⚡ Nobre ⚡**

```yaml
✅ Unidades: Nobre >> na aldeia de origem >> ≤ 3  
✅ Unidades: Nobre >> na aldeia de origem >> ≥ 1
```

> - 🔗 **Combinação de Filtros**
❌ **Não há combinação de filtros.**  
Cada condição atua de forma individual para filtrar **aldeias com entre 1 e 3 nobres**.

---


### ⚡ NT ⚡
> - **Descrição:** Aldeias com 3 ou mais nobres, prontas para novas conquistas.
> - 🏷️ **Filtro do Grupo Dinâmico – ⚡ NT ⚡**

```yaml
✅ Unidades: Nobre >> na aldeia de origem >> ≥ 3  
✅ Grupo manual: Faz parte de ⚔️ Ataque ⚔️
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Filtra aldeias com **3 ou mais nobres**, separando aquelas **prontas para novas conquistas**.

---

### 🐎 Farm 🐎
> - **Descrição:** Aldeias com cavalaria leve livre e fora do grupo de OP, ideais para coleta.
> - 🏷️ **Filtro do Grupo Dinâmico – 🐎 Farm 🐎**

```yaml
✅ Unidades: Cavalaria leve >> pertencem à aldeia >> ≥ 10  
✅ Grupo manual: Não faz parte de 🪓 OP 🪓
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Filtra aldeias com **cavalaria leve disponível** e **fora do grupo de OP**.

---

### 🌲 Coleta 💰
> - **Descrição:** Aldeias disponíveis para coleta de recursos (fora da OP).
> - 🏷️ **Filtro do Grupo Dinâmico – 🌲 Coleta 💰**

```yaml
✅ Grupo manual: Não faz parte de 🪓 OP 🪓
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Seleciona aldeias **livres de OP** para utilização em **coletas de recursos**.

---

### 🛡️ Def Mar 🛡️
> - **Descrição:** Aldeias defensivas posicionadas fora do front.
> - 🏷️ **Filtro do Grupo Dinâmico – 🛡️ Def Mar 🛡️**

```yaml
✅ Grupo manual: Faz parte de 🛡️ Defesa 🛡️  
✅ Grupo manual: Não faz parte de 🔴 Front 🔴
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Usado para destacar **aldeias defensivas fora da linha de frente** (retaguarda/backup).

---

### 🛡️ Def Front 🛡️
> - **Descrição:** Aldeias posicionadas na linha de frente com função defensiva.
> - 🏷️ **Filtro do Grupo Dinâmico – 🛡️ Def Front 🛡️**

```yaml
✅ Grupo manual: Faz parte de 🛡️ Defesa 🛡️  
✅ Grupo manual: Faz parte de 🔴 Front 🔴
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Aldeias com função **defensiva posicionadas no front**, independente de estarem ou não em combate.

---

### 🛡️ Def Front Livre 🛡️
> - **Descrição:** Aldeias defensivas do front que não estão sendo atacadas.
> - 🏷️ **Filtro do Grupo Dinâmico – 🛡️ Def Front Livre 🛡️**

```yaml
✅ Ataque a caminho: Não tem ataque(s) a caminho  
✅ Grupo manual: Faz parte de 🛡️ Defesa 🛡️  
✅ Grupo manual: Faz parte de 🔴 Front 🔴
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Filtra aldeias **defensivas na linha de frente**, que **não estão sendo atacadas no momento**.

---
### 🔰 Blind - Muito Fraco 🔰
> - **Descrição:** Aldeias do front com menos de 10k de população defensiva.
> - 🏷️ **Filtro do Grupo Dinâmico – 🔰 Blind - Muito Fraco 🔰**

```yaml
✅ Unidades de apoio: População >> ≤ 10000  
✅ Grupo manual: Faz parte de 🔴 FRONT 🔴
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Aldeias que estão no front mas **ainda sem tropas defensivas suficientes** (blindagem fraca).

---
### 🔰 Blind - Fraco 🔰
> - **Descrição:** Aldeias no front com entre 10k e 35k de população defensiva.
> - 🏷️ **Filtro do Grupo Dinâmico – 🔰 Blind - Fraco 🔰**

```yaml
✅ Unidades de apoio: População >> ≥ 10000  
✅ Unidades de apoio: População >> ≤ 35000  
✅ Grupo manual: Faz parte de 🔴 FRONT 🔴
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Usado para detectar aldeias **parcialmente blindadas**, com foco em reforço.

---

### 🔰 Blind - Médio 🔰
> - **Descrição:** Aldeias no front com blindagem intermediária entre 35k e 60k.
> - 🏷️ **Filtro do Grupo Dinâmico – 🔰 Blind - Médio 🔰**

```yaml
✅ Unidades de apoio: População >> ≥ 35000  
✅ Unidades de apoio: População >> ≤ 60000  
✅ Grupo manual: Faz parte de 🔴 FRONT 🔴
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Agrupa aldeias com blindagem entre fraca e forte, **úteis como reforço intermediário**.

---
### 🔰 Blind - Bom 🔰
> - **Descrição:** Aldeias no front com 60k ou mais de população defensiva.
> - 🏷️ **Filtro do Grupo Dinâmico – 🔰 Blind - Bom 🔰**

```yaml
✅ Unidades de apoio: População >> ≥ 60000  
✅ Grupo manual: Faz parte de 🔴 FRONT 🔴

### 🎯 Ataque Full 🎯
> - **Descrição:** Aldeias com população máxima de tropas e sem ataques em andamento.
> - 🏷️ **Filtro do Grupo Dinâmico – 🎯 Ataque Full 🎯**

```yaml
✅ População: Tropas >> ≥ 18500  
✅ Ataque em curso: Nenhum ataque(s) em curso
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Identifica aldeias com **população máxima (full)** e **disponíveis para atacar**.

---

### 🔴 Semi Full 🔴
> - **Descrição:** Aldeias com tropas entre 11k e 18,5k, disponíveis para uso.
> - 🏷️ **Filtro do Grupo Dinâmico – 🔴 Semi Full 🔴**

```yaml
✅ População: Tropas >> ≤ 18500  
✅ População: Tropas >> ≥ 11000  
✅ Ataque em curso: Nenhum ataque(s) em curso
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Detecta aldeias com **tropas entre 11k e 18,5k**, disponíveis para uso.

---
### 🚩 Refazendo Ataque 🚩
> - **Descrição:** Aldeias abaixo de 11k de tropas e sem ataques ativos.
> - 🏷️ **Filtro do Grupo Dinâmico – 🚩 Refazendo Ataque 🚩**

```yaml
✅ População: Tropas >> ≤ 11000  
✅ Ataque em curso: Nenhum ataque(s) em curso
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Seleciona aldeias com tropas abaixo de 11k e **sem ataques ativos**.

---

### 🔥 Atacando 🔥
> - **Descrição:** Aldeias com tropas em ataque ativo, usadas para controle e monitoramento.
> - 🏷️ **Filtro do Grupo Dinâmico – 🔥 Atacando 🔥**

```yaml
✅ Unidades: Bárbaro >> fora da aldeia de origem >> ≥ 1000  
✅ Unidades: Cavalaria leve >> fora da aldeia de origem >> ≥ 500  
✅ Ataque em curso: Tem ataque(s) em curso >> ≥ 1
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Identifica aldeias **com tropas em ataque ativo**, útil para monitoramento e controle.

---

### 🔟 Ataque 10% 🔟
> - **Descrição:** Aldeias com bônus ou modificação de população, ideais para ataque.
> - 🏷️ **Filtro do Grupo Dinâmico – 🔟 Ataque 10% 🔟**

```yaml
✅ Modificação: Tem >> Plantação crescente  
✅ Aldeia-bônus: Tem >> bônus de 10% na população  
✅ Grupo manual: Faz parte de ⚔️ Ataque ⚔️
```

> - 🔗 **Combinação de Filtros**  
✅ **Há combinação de filtros.**  
Seleciona aldeias no grupo ⚔️ Ataque ⚔️ que possuem **modificação OU bônus de população ativa**.

---

### 💣 Ataque 20% 💣
> - **Descrição:** Aldeias com ambos os bônus de população ativos (mod + bônus), com potência ofensiva.
> - 🏷️ **Filtro do Grupo Dinâmico – 💣 Ataque 20% 💣**

```yaml
✅ Modificação: Tem >> Plantação crescente  
✅ Aldeia-bônus: Tem >> bônus de 10% na população  
✅ Grupo manual: Faz parte de ⚔️ Ataque ⚔️
```

> - 🔗 **Combinação de Filtros**  
✅ **Há combinação de filtros.**  
Seleciona aldeias com **modificação E bônus de população ativos**, tornando-as ideais para grupos de **potência ofensiva**.

---

### 🛠️ Upar Geral 🛠️
> - **Descrição:** Aldeias com construções prioritárias que ainda não atingiram nível ideal.
> - 🏷️ **Filtro do Grupo Dinâmico – 🛠️ Upar Geral 🛠️**

```yaml
✅ Edifício Principal: Nível >> < 20  
✅ Quartel: Nível >> < 15  
✅ Estábulo: Nível >> < 10  
✅ Oficina: Nível >> < 5
```

> - 🔗 **Combinação de Filtros**  
✅ **Há combinação de filtros.**  
Todas as condições devem ser verdadeiras para que a aldeia seja filtrada. Foco em **evolução estrutural geral**.

---

### 🛠️ Upar BBs 🛠️
> - **Descrição:** Aldeias bárbaras em fase de desenvolvimento estrutural.
> - 🏷️ **Filtro do Grupo Dinâmico – 🛠️ Upar BBs 🛠️**

```yaml
✅ Grupo manual: Faz parte de BB  
✅ Edifício Principal: Nível >> < 20  
✅ Quartel: Nível >> < 10  
✅ Estábulo: Nível >> < 5
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Cada filtro atua separadamente para destacar **aldeias bárbaras em construção**.

### 🛠️ Upar Muro Front 🛠️
> - **Descrição:** Aldeias no front com muralha abaixo do nível ideal.
> - 🏷️ **Filtro do Grupo Dinâmico – 🛠️ Upar Muro Front 🛠️**

```yaml
✅ Grupo manual: Faz parte de 🔴 FRONT 🔴  
✅ Muralha: Nível >> < 20
```

> - 🔗 **Combinação de Filtros**  
❌ **Não há combinação de filtros.**  
Filtra aldeias do front cuja **muralha ainda está em processo de melhoria**.

---


**Observação:** As imagens ilustrativas dos filtros devem ser utilizadas como base para recriar os grupos no jogo.

**Autor:** Eleição