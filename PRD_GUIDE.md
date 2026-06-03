# Guia de PRD (Product Requirements Document)

## O que é um PRD?

Um **PRD (Product Requirements Document)** é um documento técnico que define os requisitos, funcionalidades e características de um produto ou feature. Ele serve como um guia detalhado para desenvolvedores, designers, product managers e stakeholders, garantindo que todos estejam alinhados sobre o que será construído.

### Objetivo Principal
- Descrever claramente o que o produto fará
- Definir escopo e limites do projeto
- Estabelecer critérios de sucesso
- Prevenir retrabalho e mudanças de escopo

---

## Como Usar um PRD

### 1. **Antes de Começar o Desenvolvimento**
- Leia o PRD completamente
- Identifique requisitos funcionais vs. não-funcionais
- Esclareça dúvidas com o product manager ou autor

### 2. **Durante o Desenvolvimento**
- Use o PRD como referência para implementação
- Verifique se está seguindo os critérios de aceição
- Comunique qualquer desvio ou impossibilidade técnica

### 3. **Validação e Testes**
- Teste contra os critérios de sucesso definidos
- Certifique-se de que todas as features listadas estão implementadas
- Documente qualquer comportamento diferente do esperado

### 4. **Após Conclusão**
- Marque como completo no documento
- Documente mudanças ou decisões de design não previstas
- Use como referência para futuras melhorias

---

## Template de PRD

```markdown
# PRD: [Nome do Projeto/Feature]

## 1. Visão Geral
**Objetivo**: Descrever brevemente qual é o objetivo principal deste projeto.

**Stakeholders**: Listar quem é responsável e interessado (Product Manager, Tech Lead, Designers, etc.)

**Data de Criação**: DD/MM/YYYY
**Versão**: 1.0

---

## 2. Contexto e Motivação
### Problema
Descrever o problema que está sendo resolvido.

### Impacto
Como este projeto resolverá o problema? Qual é o impacto esperado?

### Oportunidade
Por que agora? O que motiva a construção disto?

---

## 3. Requisitos Funcionais
O que o produto deve fazer?

### 3.1 Feature A
- **Descrição**: Explicar a feature em detalhes
- **Atores**: Quem vai usar?
- **Fluxo**: Passo a passo do que acontece
- **Critérios de Aceição**:
  - [ ] Critério 1
  - [ ] Critério 2
  - [ ] Critério 3

### 3.2 Feature B
- (Repetir estrutura acima)

---

## 4. Requisitos Não-Funcionais
Características técnicas e de qualidade.

| Requisito | Descrição | Prioridade |
|-----------|-----------|-----------|
| Performance | Deve carregar em < 2s | Alta |
| Segurança | Validar entrada de usuário | Alta |
| Acessibilidade | WCAG 2.1 AA | Média |
| Escalabilidade | Suportar 10K usuários | Média |

---

## 5. Fluxo de Usuário
Descrever o fluxo principal de uso com diagrama ou descrição textual.

```
Usuário entra → Realiza ação X → Sistema responde → Usuário vê resultado
```

---

## 6. Design e UX
- **Wireframes/Mockups**: Links ou descrição
- **Componentes Envolvidos**: Listar componentes UI/UX
- **Estados**: Comportamento em diferentes estados (carregamento, erro, sucesso)

---

## 7. Restrições e Limitações
- Limitações técnicas
- Restrições de negócio
- Dependências externas

---

## 8. Critérios de Sucesso
Como sabemos que o projeto foi bem-sucedido?

- [ ] Métrica 1: X deve ser Y
- [ ] Métrica 2: Z deve alcançar W
- [ ] Métrica 3: Feedback do usuário positivo

---

## 9. Timeline e Marcos
| Fase | Data Estimada | Responsável |
|------|----------------|------------|
| Design | DD/MM | Designer |
| Desenvolvimento | DD/MM | Desenvolvededor |
| QA | DD/MM | QA |
| Deploy | DD/MM | DevOps |

---

## 10. Riscos e Mitigação
| Risco | Probabilidade | Impacto | Mitigação |
|-------|---------------|--------|-----------|
| Tecnologia X não está pronta | Média | Alto | Usar alternativa Y |
| Atraso em dependência | Baixa | Médio | Iniciar mais cedo |

---

## 11. Perguntas Abertas e Próximos Passos
- [ ] Pergunta 1: ?
- [ ] Pergunta 2: ?

**Próximos Passos**:
1. Aprovação do PRD
2. Kickoff com o time
3. Início do desenvolvimento

---

## Histórico de Mudanças
| Versão | Data | Autor | Mudanças |
|--------|------|-------|----------|
| 1.0 | DD/MM/YYYY | Nome | Versão inicial |

```

---

## Boas Práticas ao Escrever um PRD

✅ **Faça:**
- Seja claro e específico
- Use exemplos concretos
- Defina critérios mensuráveis
- Envolva stakeholders na criação
- Mantenha atualizado
- Use linguagem acessível

❌ **Evite:**
- Ambiguidades e termos vagos
- Requisitos não realizáveis
- Documentos muito longos sem estrutura
- Omitir contexto importante
- Tecnologias prescritivas desnecessariamente
- Esquecer de revisar com o time técnico

---

## Referências
- [Product Requirements Document - Wikipedia](https://en.wikipedia.org/wiki/Product_requirements_document)
- [The Mom Test](https://www.goodreads.com/book/show/23574692-the-mom-test) - Livro sobre validação de ideias
- [Inspired by Marty Cagan](https://www.svpg.com/) - Boas práticas em product management
