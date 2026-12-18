# 🗳️ Urna Eletrônica

**Última atualização:** 03 de janeiro de 2025

<div style="display: flex; justify-content: center; align-items: center;">
    <img src="./images/urna.gif" alt="Demonstração do projeto Urna Eletrônica" width="800" />
</div>

## 📌 Sobre o projeto

O projeto **Urna Eletrônica** é uma simulação de uma **urna de votação** feita com **HTML, CSS e JavaScript puro**. O usuário digita o número do candidato no teclado da urna, confere o nome, o partido e as fotos que aparecem na tela e confirma o voto, passando por duas etapas: **Vereador** e **Prefeito**.

Foi desenvolvido durante meus estudos, com o auxílio do **curso de JavaScript da [B7Web](https://b7web.com.br/)**. Como um projeto prático para colocar em uso conceitos como manipulação do DOM, eventos e controle de estado. Todos os candidatos, nomes, partidos e fotos são **fictícios**, criados apenas para a simulação.

O que mais me chamou a atenção neste projeto foi ver o JavaScript controlando uma tela inteira: a interface muda a cada tecla pressionada, os campos de número vão sendo preenchidos um a um e a urna sabe em que etapa da votação está, reagindo de forma diferente para um candidato válido, um voto nulo ou um voto em branco.

Como é uma página estática, **não precisa de servidor**: basta abrir o `index.html` no navegador.

A aplicação possui as seguintes funcionalidades:

- **Teclado numérico:** botões de **0 a 9** clicáveis, no estilo de uma urna de verdade.
- **Votação em duas etapas:** primeiro **Vereador** (número de 5 dígitos) e depois **Prefeito** (número de 2 dígitos).
- **Campos de número com indicação do dígito atual:** os quadrados do número são montados de acordo com a etapa, e o próximo dígito a ser preenchido fica piscando.
- **Dados do candidato:** ao completar o número, a urna mostra o **nome**, o **partido** e a(s) **foto(s)** do candidato. Para prefeito, aparece também a foto do vice, em tamanho menor.
- **Voto nulo:** se o número digitado não pertence a nenhum candidato, a tela exibe **VOTO NULO**.
- **Botão BRANCO:** registra o voto em branco, exibindo **VOTO EM BRANCO** na tela.
- **Botão CORRIGE:** reinicia o voto da etapa atual, limpando o número digitado.
- **Botão CONFIRMA:** confirma o voto e avança para a próxima etapa. Só funciona se o número estiver completo ou se o voto for em branco.
- **Tela de fim:** depois da última etapa, a tela exibe **FIM** e os votos registrados ficam disponíveis no console do navegador.

### 🔄 Como funciona

1. **Dados:** o arquivo `etapas.js` guarda um array de objetos (`etapas`). Cada etapa tem o título (cargo), a quantidade de dígitos do número e a lista de candidatos, com número, nome, partido, vice (no caso de prefeito) e fotos.
2. **Início da etapa:** a função `comecarEtapa()` monta na tela os quadrados do número de acordo com a quantidade de dígitos da etapa e limpa as informações da votação anterior.
3. **Digitação:** a função `clicou(n)` escreve o número no quadrado que está piscando e passa o destaque para o próximo. Quando o último dígito é preenchido, ela chama `atualizaInterface()`.
4. **Busca do candidato:** a função `atualizaInterface()` usa `filter` para procurar na etapa atual um candidato com o número digitado. Se encontrar, mostra os dados e as fotos; se não encontrar, mostra **VOTO NULO**.
5. **Confirmação:** a função `confirma()` guarda o voto no array `votos` (com a etapa e o número ou "branco") e avança para a próxima etapa. Ao terminar todas, a tela mostra **FIM**.

## 🛠️ Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (ES6)

## 📚 O que aprendi

- **JavaScript:** uso de variáveis, funções, condicionais, laços de repetição (`for` e `for...in`) e *template literals* para montar textos e trechos de HTML.
- **Manipulação do DOM:** seleção de elementos com `querySelector`, alteração de conteúdo com `innerHTML`, controle de exibição com `style.display`, e navegação entre elementos com `nextElementSibling`.
- **Classes com JavaScript:** uso de `classList.add` e `classList.remove` para mover o destaque (piscando) de um dígito para o outro.
- **Eventos:** reação aos cliques nos botões do teclado, de branco, corrige e confirma, usando o atributo `onclick`.
- **Arrays e objetos:** estruturação dos dados em arrays de objetos, uso de `filter` para buscar candidatos e de `push` para registrar os votos.
- **Gerenciamento de estado:** controle da etapa atual, do número digitado, do voto em branco e da lista de votos, atualizando a tela a cada mudança.
- **Separação de responsabilidades:** dados em um arquivo (`etapas.js`), lógica em outro (`script.js`) e estrutura/estilo no HTML e CSS, o que permite adicionar novas etapas e candidatos sem mexer na lógica.
- **Lógica de validação:** regras para só permitir confirmar o voto quando o número está completo ou quando é voto em branco.
- **Animações com CSS:** criação do efeito de piscar com `@keyframes` e `animation`.
- **Flexbox:** organização da tela, das fotos e do teclado da urna.
- **Reprodução de uma interface real:** prática em transformar uma interface conhecida (a urna eletrônica) em uma página web interativa.

## 📄 Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.
