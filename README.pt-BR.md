<h1 align="center"> Controle Operacional Web </h1>

<p align="center">
  O <strong>Controle Operacional Web</strong> é uma aplicação acadêmica desenvolvida para simular o planejamento de operações logísticas. Permite selecionar origem, destino, motorista, veículo, cargas e condições das vias para calcular a melhor rota com o <strong>algoritmo de Dijkstra</strong>, realizando validações de segurança e conformidade.
</p>

<p align="center">
  <a href="README.md">🇺🇸 Read in English</a>
</p>

> ⚠️ **Observação:** Este projeto foi desenvolvido para fins acadêmicos e de demonstração. Os dados utilizados (motoristas, veículos, cargas, pedágios e trânsito) são **simulados** e não representam informações reais de operações logísticas.

---

## Funcionalidades

- Mapa interativo
- Seleção de origem e destino
- Seleção de motoristas e veículos
- Cálculo de rotas com o **algoritmo de Dijkstra**:
  - Menor tempo
  - Menor custo
- Seleção de encomendas
- Cadastro de paradas obrigatórias
- Cálculo do peso e volume da carga
- Validação da CNH do motorista
- Validação da categoria da CNH
- Validação do RNTRC do veículo
- Validação da licença MOPP
- Verificação de sobrecarga
- Verificação de cubagem excedida
- Simulação de chuva, tempestade, acidente e interdição
- Cálculo de pedágios
- Relatório operacional
- Sistema de auditoria
- Cenário de bloqueio por irregularidade
- Layout responsivo para computador e tablet

---

## Tecnologias utilizadas

- **HTML5:** Estrutura da aplicação, formulários, botões, listas, mapa e janelas de diálogo.
- **CSS3:** Estilização da interface, cores, espaçamentos, painéis, botões e layout responsivo.
- **JavaScript (ES6+):** Lógica da aplicação, validação de motoristas e veículos, cálculo das rotas, manipulação do DOM, relatórios e auditoria.
- **Leaflet:** Biblioteca JavaScript utilizada para criar o mapa interativo, marcadores, linhas, camadas, pedágios e rota calculada.
- **OpenStreetMap:** Fonte dos mapas utilizados como base para a visualização geográfica.
- **Algoritmo de Dijkstra:** Utilizado para encontrar a melhor rota entre as cidades, considerando menor tempo ou menor custo.
- **XAMPP ou Live Server:** Utilizado para executar o projeto localmente durante os testes.
- **GitHub:** Utilizado para armazenar e disponibilizar o código-fonte do projeto.

---

## Estrutura do projeto

```text
ControleOperacionalWeb/
├── index.html
├── styles.css
├── data.js
├── app.js
├── config.example.js
├── README.md
├── README.pt-BR.md
├── MANUAL.md
└── imagens/
```

---

## Imagens da aplicação

### Tela principal
![Tela principal](./imagens/TelaInicial.png)

### Teste com rota e carga
![Teste perfeito](./imagens/TestePerfeito.png)

### Cenário de bloqueio
![Teste bloqueado](./imagens/TesteBloqueado.png)

### Mapa sem camadas
![Mapa sem cargas](./imagens/SemCamadasMapa.png)

### Relatório operacional
![Relatório do sistema](./imagens/RelatorioSistema.png)

---

## Como Executar Localmente

### 1. Clone o repositório ou baixe os arquivos
```bash
git clone [https://github.com/CarolineGrizante/Controle-Operacional-Teoria-dos-Grafos-.git](https://github.com/CarolineGrizante/Controle-Operacional-Teoria-dos-Grafos-.git)
```

### 2. Acesse a pasta do projeto
```bash
cd Controle-Operacional-Teoria-dos-Grafos-
```

### 3. Execute a aplicação
A aplicação pode ser executada utilizando:
- **XAMPP**
- **Live Server**, através do Visual Studio Code

Caso utilize o **Live Server**, abra o arquivo `index.html` e selecione a opção **Open with Live Server**.

---

## Funcionamento do grafo

O mapa principal da aplicação representa a rede logística como um grafo:
- Cada cidade ou centro de distribuição é um nó
- Cada rodovia é uma aresta
- A distância, a velocidade, o pedágio e a condição da via são atributos da aresta
- Uma cidade pode ser acessada por mais de uma rodovia
- O algoritmo de Dijkstra compara os caminhos disponíveis
- A rota final é destacada visualmente no grafo

---

## Carga e encomendas

As encomendas são filtradas conforme a origem e o destino selecionados para a viagem.
Quando a opção de carga perigosa está desmarcada, são consideradas as encomendas normais. Quando a opção é ativada, as cargas perigosas também podem ser incluídas, desde que o motorista possua a licença MOPP.

O sistema calcula automaticamente:
- Peso total da carga
- Volume total da carga
- Percentual de utilização do veículo
- Excesso de peso
- Excesso de cubagem
- Necessidade de MOPP

---

## Trânsito e condições das vias

O projeto possui condições simuladas para demonstrar o impacto das vias no cálculo da rota:
- Normal
- Chuva
- Tempestade
- Acidente
- Interdição

As condições alteram o tempo estimado ou podem impedir a utilização de determinadas ligações.
O trânsito apresentado é simulado. A aplicação não consulta, por padrão, dados de trânsito em tempo real.

---

## Mapa real opcional

O modo principal utiliza um grafo operacional estilizado semelhante ao protótipo WPF. Esse grafo não depende de um mapa externo para funcionar.

A aplicação possui uma opção de camada geográfica real. Quando ativada, ela tenta adicionar um mapa de referência por baixo do grafo. Essa camada é opcional e não substitui:
- Os nós
- As arestas
- Os nomes das rodovias
- Os pedágios
- A rota calculada
- As regras logísticas

Caso o provedor externo não esteja disponível, o grafo operacional continua funcionando.

---

## Observações

O sistema foi desenvolvido para fins acadêmicos e de demonstração.

As informações de motoristas, veículos, cargas, condições das vias, pedágios e trânsito são **dados simulados** e não representam informações reais de operações logísticas.

O mapa utiliza dados do **OpenStreetMap** e a biblioteca **Leaflet** para a visualização e interação com as rotas.

---

## 📄 Licença

Este projeto é de código aberto e está disponível sob a [Licença MIT](LICENSE).
