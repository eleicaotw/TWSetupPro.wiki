Os grupos dinâmicos permitem classificar automaticamente as aldeias com base em filtros e condições específicas.
Abaixo estão os 22 grupos utilizados neste modelo, com suas descrições e finalidade tática:


### ⛔ Ataque a Caminho ⛔
> - **Descrição:** Aldeias que estão com comandos de ataque ativos.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_⛔ Ataque a Caminho ⛔.jpg) ou combinação, se houver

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
> - **Descrição:** Aldeias com Nobre Train completo e pronto para ataque.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_⚡ NT ⚡.jpg) ou combinação, se houver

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
> - **Descrição:** Aldeias no front com menos de 4k de blindagem. Prioridade urgente de reforço.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🔰 Blind - Muito Fraco 🔰.jpg) ou combinação, se houver

### 🔰 Blind - Fraco 🔰
> - **Descrição:** Aldeias com blindagem inferior a 7k. Precisam de reforço em breve.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🔰 Blind - Fraco 🔰.jpg) ou combinação, se houver

### 🔰 Blind - Médio 🔰
> - **Descrição:** Aldeias com blindagem razoável (entre 7k e 10k). Monitoramento contínuo.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🔰 Blind - Médio 🔰.jpg) ou combinação, se houver

### 🔰 Blind - Bom 🔰
> - **Descrição:** Aldeias com blindagem forte (> 10k). Consideradas seguras.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🔰 Blind - Bom 🔰.jpg) ou combinação, se houver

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
> - **Descrição:** Aldeias ofensivas com bônus de fazenda de 10%. Ideal para fulls pesadas.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🔟 Ataque 10% 🔟.jpg) ou combinação, se houver

### 💣 Ataque 20% 💣
> - **Descrição:** Aldeias ofensivas com bônus de fazenda de 20%. Ideal para farm e ataque leve.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_💣 Ataque 20% 💣.jpg) ou combinação, se houver

### 🛠️ Upar Geral 🛠️
> - **Descrição:** Aldeias que precisam ser evoluídas de forma geral. Atenção à estrutura.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🛠️ Upar Geral 🛠️.jpg) ou combinação, se houver

### 🛠️ Upar BBs 🛠️
> - **Descrição:** Aldeias conquistadas de bárbaras, precisam ser evoluídas rapidamente.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🛠️ Upar BBs 🛠️.jpg) ou combinação, se houver

### 🛠️ Upar Muro Front 🛠️
> - **Descrição:** Aldeias no front que precisam de prioridade no muro e defesa.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🛠️ Upar Muro Front 🛠️.jpg) ou combinação, se houver


**Observação:** As imagens ilustrativas dos filtros devem ser utilizadas como base para recriar os grupos no jogo.

**Autor:** Eleição