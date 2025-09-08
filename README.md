# 🧪 Tipos de Testes de Software: Um Guia Introdutório

Garantir a qualidade de um software vai muito além de “fazer funcionar”.  
É preciso validar **se o sistema está correto**, **se funciona bem em diferentes cenários** e **se entrega valor ao usuário**.  
Para isso, utilizamos diferentes **tipos e abordagens de testes de software**, que ajudam a encontrar falhas cedo, reduzir custos de manutenção e aumentar a confiabilidade do produto.

Este texto apresenta uma visão introdutória dos principais testes, abordando diferenças entre **testes manuais e automatizados**, e mostrando por que o equilíbrio entre eles é fundamental no planejamento de QA.

---

## 🔹 1. Categorias e níveis de teste

### 🧩 Testes Unitários
- Validam **pequenas partes do sistema** (funções, classes, métodos).
- São **rápidos, baratos** e ideais para detectar erros logo no início.
- Exemplo: verificar se a função de cálculo retorna o resultado esperado.

### 🔗 Testes de Integração
- Avaliam a comunicação entre **diferentes módulos**.
- Úteis para confirmar que o sistema funciona corretamente como um conjunto.
- Exemplo: testar se a API de login interage corretamente com o banco de dados.

### 🌐 Testes End-to-End (E2E)
- Simulam o **fluxo completo do usuário** no sistema.
- Garantem que “do início ao fim” tudo funciona, mas são **mais lentos e caros** de manter.
- Exemplo: testar o processo de compra em um e-commerce.

### ✅ Testes de Aceitação
- Validam se o sistema **atende aos requisitos de negócio**.
- São a “prova final” antes da entrega ao cliente ou produção.

### ⚡ Testes de Performance
- Avaliam **tempo de resposta, escalabilidade e robustez**.
- Importantes para sistemas que precisam suportar muitos acessos simultâneos.

---

## 🔹 2. Abordagens de Teste: Manual vs Automatizado

### 👩‍💻 Teste Manual
- Executado por pessoas, sem scripts ou ferramentas automáticas.
- Ideal para **testes exploratórios, de usabilidade e cenários criativos**, onde o julgamento humano é essencial.
- **Vantagens:** flexível, baixo custo inicial, sensível a nuances de interface.  
- **Desvantagens:** lento, mais sujeito a erros humanos, difícil de escalar.

### ⚙️ Teste Automatizado
- Feito por meio de **scripts e ferramentas** (como Cypress, Jest, Selenium).
- Excelente para tarefas **repetitivas e de grande escala**, como regressão ou performance.
- **Vantagens:** rápido, confiável, integra bem com pipelines de CI/CD.  
- **Desvantagens:** exige investimento inicial e manutenção constante dos scripts.

### 🔀 O Melhor dos Dois Mundos
Na prática, o cenário ideal é **combinar os dois**:
- Automatizar o que é repetitivo, crítico e de fácil codificação.
- Manter o manual para explorar, avaliar usabilidade e validar cenários complexos.

---

## 🔹 3. Por que isso importa para um QA (mesmo iniciante)?

Como alguém que está começando na área, entender esses conceitos mostra que você:
- Tem **consciência de custo e valor** dos diferentes testes.  
- Sabe que nem tudo deve ser automatizado e que cada teste tem um propósito.  
- Consegue **pensar em qualidade de forma estratégica**, e não só operacional.  

> Isso é exatamente o que equipes de desenvolvimento esperam de um QA júnior:  
> **curiosidade, visão de conjunto e disposição para aprender ferramentas e práticas.**

---

## 🔹 4. Conclusão

Testes de software não são apenas uma etapa final, mas parte integrante do ciclo de desenvolvimento.  
Um bom planejamento, que equilibre testes manuais e automatizados em diferentes níveis, garante:  

- **Menos retrabalho** e redução de custos.  
- **Maior velocidade** de feedback para a equipe.  
- **Mais confiança** na entrega final para o cliente.  

> Em resumo: qualidade não é acaso, é resultado de um bom processo de testes.  

---

## 📚 Referências

- [Atlassian – Tipos de testes de software](https://www.atlassian.com/br/continuous-delivery/software-testing/types-of-software-testing)  
- [ZapTest – Testes manuais: o que são, tipos, processos e ferramentas](https://www.zaptest.com/pt-br/testes-manuais-o-que-e-tipos-processos-abordagens-ferramentas-mais)  
- [Innowise – Manual vs. Automated Testing](https://innowise.com/pt/blog/qa-dilemma-manual-test-vs-automated-test/)  
- [Medium – Os tipos de testes em QA](https://medium.com/@runawayez/os-tipos-de-testes-em-qa-9d2961df3fb5) 
