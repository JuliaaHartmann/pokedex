# 🔴 Pokédex

Aplicação web desenvolvida com Angular e TypeScript para explorar o universo Pokémon, consultar informações detalhadas e organizar uma coleção de favoritos.

O projeto consome dados da PokéAPI e utiliza recursos do Angular para organização de componentes, serviços, navegação e gerenciamento de estado.

<p align="center">
  <img src="https://img.shields.io/badge/Angular-22-DD0031?style=flat&logo=angular&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-6-3178C6?style=flat&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/RxJS-7-B7178C?style=flat&logo=reactivex&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/API-Pok%C3%A9API-EF5350?style=flat" />
</p>

---

<p align="center">
  <a href="https://juliaahartmann.github.io/pokedex/pokemon">
    <img src="https://img.shields.io/badge/ACESSAR%20APLICA%C3%87%C3%83O-Pok%C3%A9dex-EF5350?style=for-the-badge" />
  </a>
</p>

---

## 📌 Sobre o projeto

A Pokédex é uma aplicação web que permite explorar informações sobre diferentes Pokémon por meio da integração com a PokéAPI.

A aplicação possibilita consultar características individuais, visualizar atributos, navegar entre Pokémon e manter uma coleção pessoal de favoritos.

## ⚙️ Funcionalidades

### 🔴 1. Listagem de Pokémon

- Consulta e exibição de Pokémon disponibilizados pela PokéAPI.
- Visualização de nome, imagem e tipos.
- Acesso aos detalhes individuais.

### 🔎 2. Detalhes do Pokémon

- Visualização de informações individuais.
- Consulta de tipos e habilidades.
- Exibição de altura e peso.
- Visualização de atributos como HP, ataque e defesa.
- Exibição da imagem oficial.
- Reprodução de áudio quando disponível.

### ⭐ 3. Favoritos

- Adicionar Pokémon aos favoritos.
- Remover Pokémon da lista de favoritos.
- Persistência dos favoritos no navegador utilizando LocalStorage.

### 🔄 4. Navegação

- Navegação entre a listagem e os detalhes.
- Acesso ao Pokémon anterior e próximo a partir da tela de detalhes.

---

## 📋 Resumo das funcionalidades

| Módulo | Principais funcionalidades |
|---|---|
| 🔴 Listagem | Consulta e visualização de Pokémon |
| 🔎 Detalhes | Tipos, habilidades, atributos, altura e peso |
| ⭐ Favoritos | Adicionar, remover e persistir favoritos |
| 🔄 Navegação | Acesso aos detalhes e navegação entre Pokémon |

---

## 🛠️ Tecnologias utilizadas

| Categoria | Tecnologias |
|---|---|
| Linguagem | TypeScript |
| Framework | Angular |
| Programação reativa | RxJS |
| Interface | HTML, CSS e Bootstrap 5 |
| Ícones | Bootstrap Icons |
| API | PokéAPI |
| Persistência local | LocalStorage |
| Testes | Vitest |
| Ferramentas | Angular CLI, npm e Prettier |

---

## 🧩 Implementação

O projeto utiliza recursos do Angular para organizar a aplicação e facilitar sua manutenção:

- **Componentes standalone:** organização das funcionalidades em componentes independentes.
- **Angular Router:** gerenciamento da navegação entre páginas.
- **Lazy Loading:** carregamento sob demanda.
- **Services:** centralização das operações de acesso aos dados.
- **Angular Signals:** gerenciamento de estado reativo.
- **RxJS:** composição e transformação de operações assíncronas.
- **Injeção de dependências:** organização e utilização dos serviços.

---

## 🌐 API utilizada

Os dados dos Pokémon são obtidos por meio da [PokéAPI](https://pokeapi.co/), uma API pública que disponibiliza informações sobre o universo Pokémon.

---

## ▶️ Como executar localmente

### Pré-requisitos

- Node.js
- npm

### Instalação

**1. Clone o repositório**

```bash
git clone https://github.com/JuliaaHartmann/pokedex.git
```

**2. Acesse a pasta do projeto**

```bash
cd pokedex
```

**3. Instale as dependências**

```bash
npm install
```

**4. Execute a aplicação**

```bash
npm start
```

A aplicação ficará disponível em:

```text
http://localhost:4200/
```

### Build

Para gerar a versão de produção:

```bash
npm run build
```

### Testes

Para executar os testes automatizados:

```bash
npm test
```

---

## 👩‍💻 Autoria

**Júlia Hartmann**

GitHub: [@JuliaaHartmann](https://github.com/JuliaaHartmann)
