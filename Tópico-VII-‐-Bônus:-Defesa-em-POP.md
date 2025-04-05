
# 🛡️ Sistema de Defesa por População (POP) no Tribal Wars
**Guia Explicativo | by Eleição**

Esse guia tem como meta ajudar tribos a se consolidarem com seus sistemas defensivos.

---

## 📌 Introdução

Este é um sistema de defesa **fácil, rápido e otimizado** para o Tribal Wars, baseado na contagem de **POP (População)** defensiva ao invés de pacotes fixos de unidades.  

Embora **não seja o método mais preciso**, sua principal vantagem é a agilidade para calcular e distribuir as defesas com o apoio de scripts e tabelas práticas.

---

## ⚙️ Como Funciona o Sistema de POP?

Ao invés de solicitar defesas por pacotes como “10k de Lanceiros” ou “10k de Espadas”, usamos o valor total de **POP defensiva** enviada.

### ✨ Cálculo da POP (baseado na força defensiva da unidade):

- **1 Lanceiro** 🪓 = 1 POP  
- **1 Espada** 🛡️ = 1 POP  
- **1 Arqueiro** 🏹 = 1 POP  
- **1 Cavalaria Pesada (CP)** 🐴 = 4 POP

> ⚠️ **Importante**:  
> Aqui, **consideramos a força defensiva** de cada unidade, e **não a ocupação real na fazenda**.  
> A CP, mesmo ocupando mais espaço, é contada como 4 POP por ter maior valor defensivo.

---

## 📊 Tabela: POP x Quantidade de Fulls Suportados

| POP           | Aguenta Quantos Fulls |
|---------------|------------------------|
| 20K de POP    | Aguenta 1 FULL ATK     |
| 30K de POP    | Aguenta 2 FULL ATK     |
| 40K de POP    | Aguenta 3 FULL ATK     |
| 50K de POP    | Aguenta 4 FULL ATK     |
| 60K de POP    | Aguenta 5 FULL ATK     |
| 70K de POP    | Aguenta 6 FULL ATK     |
| 80K de POP    | Aguenta 7 FULL ATK     |

➡️ A partir de 80K, a lógica muda:

| POP           | Aguenta Quantos Fulls |
|---------------|------------------------|
| 80K de POP    | Aguenta 8 FULL ATK     |
| 90K de POP    | Aguenta 9 FULL ATK     |
| 100K de POP   | Aguenta 10 FULL ATK    |
| 110K de POP   | Aguenta 11 FULL ATK    |
| 120K de POP   | Aguenta 12 FULL ATK    |
| 130K de POP   | Aguenta 13 FULL ATK    |
| 140K de POP   | Aguenta 14 FULL ATK    |

### 🧠 Lógica do cálculo:
- Até **7 fulls**: 10k de POP por full  
- A partir do **8º full**: base de 80k + 10k por full adicional  
- A partir do **15º full**: cada full adicional passa a custar **5k de POP**

---

## ⚠️ Margem de Segurança

Sempre adicione **+4 fulls extras** no cálculo para evitar brechas na defesa.  

📌 Exemplo:  
Se a previsão é de 8 fulls inimigos, **solicite defesa para 12 fulls**.

---

## 🕸️ Tática Avançada: Defesa em Formato de Teia

Ao invés de mandar toda a defesa de uma aldeia só, distribua os apoios em **múltiplas aldeias com pequenas quantidades**.  

💡 **Exemplo:**  
- Ao invés de enviar **20.000 de POP da aldeia A para a aldeia B**,  
- Envie **200 de POP de 100 aldeias diferentes** para a aldeia B.

✅ **Vantagem:**  
Se a aldeia B for zerada, você perderá **apenas 1% das tropas** de cada aldeia, tornando a recuperação muito mais rápida.

---

## 🧪 Scripts Utilitários

### 🔍 1. Verificar Quantos Fulls sua POP Segura

**Script:**  
```javascript
javascript:$.getScript('https://twscripts.dev/scripts/defenseHealthCheck.js');
```

📌 **Como usar:**  
- Acesse a aldeia onde deseja calcular a defesa.  
- Execute o script a partir da barra de favoritos.  
- Ele mostrará automaticamente **quantos fulls sua aldeia pode segurar com a POP atual**.

---

### 📤 2. Script de Apoio em Massa

**Script:**  
```javascript
javascript: var heavyCav=4; $.getScript('https://dl.dropboxusercontent.com/s/idwa7mmpn6nxl3l/supportSender.js?dl=0');void 0;
```

📌 **O que faz:**  
- Envia pedidos de apoio automáticos.  
- Calcula a POP automaticamente (CP já entra como 4 POP).  
- Basta inserir a quantidade de POP desejada no final do script.

📽️ **Vídeo de apoio ao uso do script:**  
🔗 [Assistir no YouTube](https://www.youtube.com/watch?v=OxGmANE6aso)

---

## 📚 Informações Complementares

✔️ Confirme se a **coordenada está correta** no envio de tropas  
✔️ Se necessário marcar **horário mínimo ou máximo** para chegada, ative a opção no envio  
✔️ **Nunca envie defesa do front para blindagem**  
✔️ Use o **grupo “Defesa Mar”** para apoio padrão e organização  
✔️ **Separe as defesas entre front e back** no envio  
✔️ Priorize sempre **a organização visual dos grupos** com símbolos e afiliações

---

## ✅ Resumo Final

- Sistema baseado em POP torna o gerenciamento mais rápido e padronizado.  
- Cavalaria Pesada equivale a 4 POP (por força defensiva).  
- Utilize scripts para automatizar cálculos e envios.  
- Sempre calcule +4 fulls como margem.  
- Prefira distribuir defesas em **formato de teia** para evitar prejuízos altos em caso de perdas.

---

Se tiver dúvidas, poste no fórum ou entre em contato com o responsável pelo sistema.  
**Assinado: Eleição**