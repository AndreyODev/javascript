# JavaScript

Repositório de estudos de JavaScript: exemplos e exercícios de um curso, organizados por assunto. Os arquivos da raiz cobrem a linguagem em si e as pastas tratam de DOM, eventos, POO, arrays e funções nativas. Cada pasta com `index.html` carrega os scripts do seu tema no navegador.

## Conteúdo

### Raiz: fundamentos da linguagem

| Assunto | Arquivos |
|---|---|
| Variáveis e operadores | `variavel.js`, `operadores.js` |
| Estruturas condicionais e laços | `estrutura_condicional.js`, `switch.js`, `loop-for.js`, `loop_while.js` |
| Arrays e funções | `array.js`, `funcao.js` |
| Objetos | `objeto.js`, `objeto_literal_dinamico.js`, `json.js` |
| Construtores, fábricas e protótipos | `funcao_construtora.js`, `funcao_construtora_encapsulada.js`, `funcao_factory.js`, `prototype.js` |
| Classes | `classe.js` |
| Datas, temporizadores e erros | `manipulacao_datas.js`, `setTimeout_setInterval.js`, `controle_tempo.html`, `tratamento_erros.js` |
| JavaScript externo | `javascript_externo.js`, `index.html` |

### Pastas

| Pasta | Conteúdo |
|---|---|
| [`DOM/`](DOM) | Seleção e manipulação de elementos, atributos, classes, formulários e navegação entre elementos |
| [`eventos/`](eventos) | Eventos de mouse, teclado, formulário, interface e foco/blur, as três abordagens de registro de eventos e o material `eventos.pdf` |
| [`POO/`](POO) | Paradigma, classes e objetos, métodos, abstração, encapsulamento, herança e polimorfismo |
| [`metodos_arrays/`](metodos_arrays) | `filter`, `forEach`, `map`, `reduce` e outros métodos úteis |
| [`funcoes_nativas/`](funcoes_nativas) | Callbacks, datas, `isNaN`, manipulação de texto e métodos matemáticos |

## Como usar

Não há dependências nem build. Para as páginas, abra o `index.html` da pasta no navegador (ou sirva o repositório, por exemplo com `python3 -m http.server 8000`). Os scripts que não usam o DOM podem ser executados com Node.js:

```bash
node loop-for.js
```

Scripts que dependem do navegador (como os de `DOM/` e `eventos/`) precisam ser abertos pelas páginas HTML correspondentes.
