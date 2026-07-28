# 🐶 Pandora Run

Um divertido jogo **endless runner para navegador**, protagonizado pela Pandora, uma shih-tzu branca que precisa correr, pular obstáculos e coletar o máximo de petiscos possível.

O projeto foi desenvolvido utilizando **HTML, CSS e JavaScript**, sem a necessidade de bibliotecas ou frameworks externos.

---

## 🎮 Sobre o jogo

Em **Pandora Run**, a personagem corre automaticamente por um cenário colorido e divertido.

O jogador deve controlar os pulos da Pandora para:

* desviar dos obstáculos;
* coletar petiscos;
* acumular pontos;
* sobreviver pelo maior tempo possível;
* superar o próprio recorde.

Conforme a partida avança, a velocidade aumenta progressivamente, deixando o desafio cada vez mais difícil.

---

## 🕹️ Como jogar

### No computador

* Pressione a tecla **Espaço** para fazer a Pandora pular.
* Também é possível utilizar o clique do mouse, caso essa função esteja habilitada.

### No celular

* Toque na tela para fazer a Pandora pular.

O objetivo é evitar os obstáculos e coletar o maior número possível de petiscos.

---

## ✨ Funcionalidades

* 🐕 Pandora como personagem principal;
* 🏃 sistema de corrida infinita;
* 🍪 petiscos colecionáveis;
* 🚧 obstáculos variados;
* ⬆️ aumento progressivo da velocidade;
* 🧮 placar em tempo real;
* 🏆 recorde salvo no navegador;
* 📱 suporte para computador e celular;
* 💥 efeitos visuais ao coletar petiscos;
* 🎬 tela inicial;
* ☠️ tela de game over;
* 🔄 botão para jogar novamente;
* 👤 possibilidade de identificação do jogador;
* 🌐 funcionamento direto no navegador;
* ⚡ projeto leve e otimizado.

---

## 🛠️ Tecnologias utilizadas

* **HTML5** — estrutura do jogo;
* **CSS3** — interface, cenário e animações;
* **JavaScript** — movimentação, colisões, pontuação e lógica do jogo;
* **LocalStorage** — armazenamento do recorde no navegador.

---

## 📂 Estrutura do projeto

```text
pandora-run/
│
├── index.html
├── style.css
├── script.js
│
├── assets/
│   ├── images/
│   │   ├── pandora.png
│   │   ├── petisco.png
│   │   ├── obstaculo.png
│   │   └── background.png
│   │
│   └── sounds/
│       ├── jump.mp3
│       ├── collect.mp3
│       └── game-over.mp3
│
└── README.md
```

> A estrutura pode variar caso todo o código esteja reunido em apenas um arquivo HTML.

---

## 🚀 Como executar o projeto

### Opção 1 — Abrir diretamente

1. Faça o download ou clone o repositório.
2. Abra a pasta do projeto.
3. Clique duas vezes no arquivo `index.html`.
4. O jogo será aberto no navegador.

### Opção 2 — Clonar com Git

```bash
git clone https://github.com/SEU-USUARIO/pandora-run.git
```

Depois, entre na pasta:

```bash
cd pandora-run
```

Abra o arquivo `index.html` no navegador.

### Opção 3 — Utilizar o Live Server

Caso esteja usando o Visual Studio Code:

1. Instale a extensão **Live Server**.
2. Clique com o botão direito no arquivo `index.html`.
3. Selecione **Open with Live Server**.

---

## 🌐 Demonstração online

O jogo poderá ser publicado gratuitamente utilizando o **GitHub Pages**.

Depois da publicação, adicione o endereço aqui:

```text
https://SEU-USUARIO.github.io/pandora-run/
```

---

## 📸 Prévia do jogo

Adicione uma imagem ou GIF do jogo dentro da pasta do projeto e substitua o caminho abaixo:

```markdown
![Prévia do Pandora Run](./assets/images/pandora-run-preview.png)
```

Resultado esperado:

![Prévia do Pandora Run](./assets/images/pandora-run-preview.png)

---

## 🐾 Como alterar a imagem da Pandora

Para utilizar outra imagem da personagem:

1. Acesse a pasta de imagens do projeto.
2. Substitua o arquivo atual da Pandora.
3. Mantenha o mesmo nome utilizado pelo código.

Exemplo:

```text
assets/images/pandora.png
```

Caso utilize um nome diferente, altere também o caminho da imagem no HTML, CSS ou JavaScript:

```javascript
const pandoraImage = "./assets/images/nova-pandora.png";
```

Para um melhor resultado, utilize uma imagem:

* em formato PNG;
* com fundo transparente;
* com boa resolução;
* com a Pandora virada para a direção da corrida;
* com espaço suficiente ao redor da personagem.

---

## 🏆 Sistema de pontuação

A pontuação aumenta conforme a Pandora avança e coleta petiscos.

O melhor resultado é armazenado utilizando o `localStorage` do navegador. Dessa forma, o recorde continua salvo mesmo depois que a página é fechada.

Exemplo:

```javascript
localStorage.setItem("pandoraRunRecord", recorde);
```

Para recuperar o recorde:

```javascript
const recordeSalvo =
  Number(localStorage.getItem("pandoraRunRecord")) || 0;
```

---

## 📱 Responsividade

O jogo foi pensado para funcionar em diferentes tamanhos de tela:

* computadores;
* notebooks;
* tablets;
* celulares Android;
* iPhones.

Os controles por toque permitem jogar sem a necessidade de teclado.

---

## 🔮 Melhorias futuras

Algumas funcionalidades que poderão ser adicionadas posteriormente:

* diferentes tipos de petiscos;
* novos obstáculos;
* seleção de personagens;
* roupas e acessórios para a Pandora;
* sistema de moedas;
* loja de itens;
* missões diárias;
* ranking online;
* conquistas;
* fases temáticas;
* efeitos sonoros;
* música de fundo;
* sistema de vidas;
* modo noturno;
* compartilhamento da pontuação;
* integração com banco de dados;
* versão instalável como PWA.

---

## 🤝 Contribuições

Contribuições são bem-vindas.

Para contribuir:

1. Faça um fork do projeto.
2. Crie uma nova branch:

```bash
git checkout -b minha-melhoria
```

3. Faça as alterações desejadas.
4. Salve as alterações:

```bash
git commit -m "Adiciona nova funcionalidade"
```

5. Envie para o seu repositório:

```bash
git push origin minha-melhoria
```

6. Abra um Pull Request.

---

## 🐛 Problemas e sugestões

Encontrou algum erro ou tem uma ideia para melhorar o jogo?

Abra uma **Issue** no GitHub descrevendo:

* o problema encontrado;
* o dispositivo utilizado;
* o navegador;
* como reproduzir o erro;
* imagens ou vídeos, quando possível.

---

## 📄 Licença

Este projeto está disponível para fins de aprendizado, demonstração e desenvolvimento pessoal.

Antes de reutilizar comercialmente as imagens, sons ou outros recursos visuais, verifique as respectivas licenças.

Você também pode adicionar uma licença oficial ao repositório, como a **MIT License**.

---

## 👨‍💻 Autor

Desenvolvido por **Mário Lucas Alves**.

Projeto inspirado na Pandora, uma pequena shih-tzu branca que agora também é protagonista de um jogo. 🐶💙

---

## ⭐ Apoie o projeto

Caso tenha gostado do **Pandora Run**, deixe uma estrela no repositório.

Isso ajuda o projeto a alcançar mais pessoas e incentiva o desenvolvimento de novas funcionalidades.

---

<p align="center">
  Feito com ❤️, JavaScript e muitos petiscos para a Pandora.
</p>
