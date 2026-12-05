# Guia & Wiki de Rain World (Java Swing)

# Sobre o Projeto
Um programa informativo em formato de guia/wiki interativo inspirado no jogo eletrônico *Rain World*. O objetivo principal é catalogar dados de criaturas, regiões e mecânicas do jogo através de uma interface de terminal temática.

O projeto foi desenvolvido em **Java** utilizando o **Apache NetBeans**, aplicando o padrão de arquitetura **MVC (Model-View-Controller)**.

> **Nota sobre Direitos Autorais:** Este projeto utiliza imagens e ícones oficiais obtidos na Wiki oficial de Rain World. O programa foi desenvolvido **exclusivamente para fins acadêmicos e sem fins lucrativos**, respeitando os direitos autorais da *Videocult* e *Akupara Games*.

---

# Tecnologias e Funcionalidades

# Tecnologias Utilizadas
* **Linguagem:** Java (JDK 8 ou superior)
* **Interface Gráfica:** Java Swing
* **IDE:** Apache NetBeans

# Principais Mecânicas e Funcionalidades
* **Navegação Dinâmica:** Sistema de troca de painéis (`JPanel`) no mesmo container (`jDesktop`) mantendo a resolução adaptativa.
* **Bestiário Completo:** 57 criaturas cadastradas com atributos de nome, tipo, ameaça, descrição, dica de combate e ícone redimensionado em tempo real.
* **Busca em Tempo Real:** Filtro textual dinâmico utilizando `DocumentListener` na barra de pesquisa.
* **Filtros Combinados:** Filtragem por categorias (*Lagartos, Artrópodes, Plantas, Especiais, Outros*) e níveis de ameaça (*Pacífico, Hostil, Agressivo*).
* **Estrutura MVC:** Separação clara entre as telas (Visão), controladores de regra de negócio e os modelos de dados.

---

# Status do Projeto
O projeto se encontra em estado funcional demonstrativo. Devido a limitações de tempo e cronograma acadêmico:
- [x] Tela de Bestiário (100% funcional com busca, filtros e 57 cadastros)
- [x] Tela de Campanhas
- [x] Navegação e estrutura base das telas
- [ ] Tela de Regiões (Estrutura funcional, cadastros parciais)
- [ ] Tela de Conquistas (Estrutura funcional, cadastros parciais)
- [ ] Calculador de Karma (Pendente de implementação)

---

### Demonstração em Vídeo

[Assista ao vídeo no YouTube]([https://youtu.be](https://youtu.be/_vtL7gbONCE))

> ⚠️ **Importante:** Por ser longo, o vídeo foi acelerado para atender às regras da plataforma. **Assista na velocidade 0.5x** para vê-lo na velocidade original.

# Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
