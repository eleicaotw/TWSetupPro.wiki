Os grupos dinâmicos permitem classificar automaticamente as aldeias com base em filtros e condições específicas.
Abaixo estão os 22 grupos utilizados neste modelo, com suas descrições e finalidade tática:


### ⛔ Ataque a Caminho ⛔
> - **Descrição:** Aldeias que estão com comandos de ataque ativos.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_⛔ Ataque a Caminho ⛔.jpg) ou combinação, se houver

### ❌ Sem Grupo ❌
> - **Descrição:** Aldeias que não pertencem a nenhum grupo dinâmico ou manual. Útil para revisão de organização.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_❌ Sem Grupo ❌.jpg) ou combinação, se houver

### ⚡ Nobre ⚡
> - **Descrição:** Aldeias que possuem entre 1 a 3 nobres disponíveis.
> ### 🏷️ **Filtro do Grupo Dinâmico – ⚡ Nobre ⚡**

```yaml
✅ Unidades: Nobre >> na aldeia de origem >> ≤ 3  
✅ Unidades: Nobre >> na aldeia de origem >> ≥ 1
```

### 🔗 **Combinação de Filtros**
❌ **Não há combinação de filtros.**  
Cada condição atua de forma individual para filtrar **aldeias com entre 1 e 3 nobres**.

---


### ⚡ NT ⚡
> - **Descrição:** Aldeias com Nobre Train completo e pronto para ataque.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_⚡ NT ⚡.jpg) ou combinação, se houver

### 🐴 Farm 🐴
> - **Descrição:** Aldeias usadas para farm (ataque a bárbaras ou jogadores com tropas leves).
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🐴 Farm 🐴.jpg) ou combinação, se houver

### 🌲 Coleta 💰
> - **Descrição:** Aldeias configuradas com coleta ativa de recursos.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🌲 Coleta 💰.jpg) ou combinação, se houver

### 🛡️ Def Mar 🛡️
> - **Descrição:** Aldeias defensivas para serem utilizadas em blindagem geral.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🛡️ Def Mar 🛡️.jpg) ou combinação, se houver

### 🛡️ Def Front 🛡️
> - **Descrição:** Aldeias defensivas posicionadas no front, que estão sob ataque.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🛡️ Def Front 🛡️.jpg) ou combinação, se houver

### 🛡️ Def Front Livre 🛡️
> - **Descrição:** Aldeias defensivas no front que estão livres, sem receber ataques.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🛡️ Def Front Livre 🛡️.jpg) ou combinação, se houver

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
> - **Descrição:** Aldeias ofensivas com tropas completas, prontas para ofensivas.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🎯 Ataque Full 🎯.jpg) ou combinação, se houver

### 🔴 Semi Full 🔴
> - **Descrição:** Aldeias ofensivas com composição parcial. Devem completar tropas.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🔴 Semi Full 🔴.jpg) ou combinação, se houver

### 🚩 Refazendo Ataque 🚩
> - **Descrição:** Aldeias ofensivas que já atacaram e estão recompondo tropas.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🚩 Refazendo Ataque 🚩.jpg) ou combinação, se houver

### 🔥 Atacando 🔥
> - **Descrição:** Aldeias com comandos de ataque em andamento. Em operação ofensiva.
> - **Filtro(s) aplicado(s):** ![Filtro](filtro_🔥 Atacando 🔥.jpg) ou combinação, se houver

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