## Lamborghini Garage (React Native + Expo)

<p align="center">
  <img src="https://img.shields.io/badge/Expo-49.0-000000?style=for-the-badge&logo=expo"/>
  <img src="https://img.shields.io/badge/React%20Native-0.72-61DAFB?style=for-the-badge&logo=react"/>
  <img src="https://img.shields.io/badge/TypeScript-5.1-3178C6?style=for-the-badge&logo=typescript"/>
  <img src="https://img.shields.io/badge/Axios-1.6.2-5A29E4?style=for-the-badge&logo=axios"/>
</p>

<div align="center">
  <b>🇧🇷 Português | <a href="#english-version">🇺🇸 English below</a></b>
</div>

---

## 📑 Sumário | Table of Contents
- [Sobre o Projeto | About](#sobre-o-projeto--about)
- [Funcionalidades | Features](#funcionalidades--features)
- [Tecnologias | Technologies](#tecnologias--technologies)
- [Estrutura | Structure](#estrutura--structure)
- [Configuração | Configuration](#configuração--configuration)
- [Instalação e Execução | Setup & Run](#instalação-e-execução--setup--run)
- [Exemplo de Dados | Data Example](#exemplo-de-dados--data-example)
- [Preview](#preview)
- [Uso | Usage](#uso--usage)
- [📖 Glossário | Glossary](#-glossário--glossary)
- [Autor | Author](#autor--author)

---

## Sobre o Projeto | About

**PT-BR:**
> Aplicativo em React Native/Expo para visualizar e navegar por uma galeria de carros Lamborghini. O app permite navegar entre diferentes modelos, visualizar imagens, preços e informações dos veículos através de uma interface elegante e responsiva.

**EN:**
> React Native/Expo app to view and navigate through a Lamborghini car gallery. The app allows browsing between different models, viewing images, prices, and vehicle information through an elegant and responsive interface.

---

## 🚀 Funcionalidades | Features

**PT-BR:**
- Galeria de carros Lamborghini com navegação
- Visualização de imagens em alta qualidade
- Informações detalhadas dos veículos (nome, ano, preço)
- Interface responsiva e elegante
- Navegação entre modelos com botões de controle
- Integração com API externa para dados dos carros

**EN:**
- Lamborghini car gallery with navigation
- High-quality image viewing
- Detailed vehicle information (name, year, price)
- Responsive and elegant interface
- Navigation between models with control buttons
- External API integration for car data

---

## 🚀 Tecnologias | Technologies

**PT-BR:**
- React Native 0.72.6
- Expo SDK 49
- TypeScript 5.1
- Axios 1.6.2
- React 18.2.0

**EN:**
- React Native 0.72.6
- Expo SDK 49
- TypeScript 5.1
- Axios 1.6.2
- React 18.2.0

---

## Exemplo de Dados | Data Example

**PT-BR:**
Exemplo do payload retornado pela API pública utilizada no app.

**EN:**
Example payload returned by the public API used by the app.

```json
{ "cars": [ { "id": 1, "carName": "2015 Lamborghini Huracán GT3", "releaseYear": 2015, "price": "$450,000" }, { "id": 2, "carName": "Aventador LP 700-4", "releaseYear": 2011, "price": "$393,695" }, { "id": 3, "carName": "Aventador LP 750-4 Superveloce", "releaseYear": 2015, "price": "$493,069" }, { "id": 4, "carName": "Countach 25th Anniversary", "releaseYear": 1988, "price": "$400,000" }, { "id": 5, "carName": "Countach LP400", "releaseYear": 1974, "price": "$500,000" }, { "id": 6, "carName": "Diablo GT", "releaseYear": 1999, "price": "$575,000" }, { "id": 7, "carName": "Huracán Gr.4", "releaseYear": 2014, "price": "$300,000" }, { "id": 8, "carName": "Huracán LP 610-4", "releaseYear": 2014, "price": "$274,390" }, { "id": 9, "carName": "Miura P400 Bertone Prototype CN.0706", "releaseYear": 1966, "price": "$1,200,000" }, { "id": 10, "carName": "Veneno", "releaseYear": 2013, "price": "$4,500,000" } ] }
```

Fonte | Source: [API Lamborghini Fake Data](https://digitalinnovationone.github.io/fake-data-api-lamborghini/api/lamborghini.json)

---

## 🗂️ Estrutura | Structure
```
src/
├── api/
│   └── getCars.ts
├── components/
│   ├── BuyButton/
│   ├── CardView/
│   └── Divider/
├── constants/
│   └── car.ts
└── screens/
    └── GarageScreen/
```

---

## ⚙️ Configuração | Configuration

**PT-BR:**
- Não requer `.env`.
- Node.js LTS recomendado e Expo CLI instalado globalmente.

**EN:**
- No `.env` required.
- Node.js LTS recommended and Expo CLI installed globally.

---

## ⚙️ Instalação e Execução | Setup & Run

**PT-BR:**
1. **Pré-requisitos:** Node.js e npm/yarn; Expo CLI (opcional)
2. **Instale as dependências:**
   ```bash
   npm install
   ```
3. **Execute com Expo:**
   ```bash
   npm run start
   npm run android   # Emulador/Dispositivo Android
   npm run ios       # Simulador iOS (macOS)
   npm run web       # Web
   ```

**EN:**
1. **Prerequisites:** Node.js and npm/yarn; Expo CLI (optional)
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Run with Expo:**
   ```bash
   npm run start
   npm run android   # Android emulator/device
   npm run ios       # iOS simulator (macOS)
   npm run web       # Web
   ```

---

## Preview

<div align="center">
  <p><strong>Interface do aplicativo Lamborghini Garage</strong></p>
  <p>O app apresenta uma interface elegante com elementos visuais característicos da marca Lamborghini, incluindo:</p>
  <ul style="text-align: left; display: inline-block;">
    <li>Logo da Lamborghini</li>
    <li>Galeria de carros com navegação</li>
    <li>Informações detalhadas dos veículos</li>
    <li>Design responsivo e moderno</li>
  </ul>
</div>

## Uso | Usage

**PT-BR:**
1. Abra o aplicativo para visualizar a galeria de carros Lamborghini
2. Use os botões "<" e ">" para navegar entre os diferentes modelos
3. Visualize as informações do carro (nome, ano, preço) e a imagem
4. Explore a interface elegante com elementos visuais característicos da marca

**EN:**
1. Open the app to view the Lamborghini car gallery
2. Use the "<" and ">" buttons to navigate between different models
3. View car information (name, year, price) and image
4. Explore the elegant interface with characteristic brand visual elements

---

## 📖 Glossário | Glossary

**PT-BR:**

- **CAR_API_BASE_URL**: URL da API que retorna a lista de carros Lamborghini em formato JSON. Valor atual definido em `src/constants/car.ts`.
  - EN: API URL that returns the Lamborghini cars list in JSON format. Current value defined in `src/constants/car.ts`.

**EN:**

- **CAR_ASSETS_BASE_URL**: URL base das imagens PNG dos carros (acessadas por `id`). Valor atual definido em `src/constants/car.ts`.
  - EN: Base URL for car PNG images (accessed by `id`). Current value defined in `src/constants/car.ts`.

---

## 👨‍💻 Autor | Author

**PT-BR:**

<div align="center">

**Rodolfo M. F. Abreu**  
Desenvolvedor de software apaixonado por tecnologia, aprendizado contínuo e boas práticas de programação. Sempre em busca de novos desafios e oportunidades para colaborar em projetos inovadores.

[![GitHub](https://img.shields.io/badge/GitHub-rodolfomfabreu-black?style=for-the-badge&logo=github)](https://github.com/salamandery)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rodolfo%20Abreu-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/rodolfo-marques-ferreira-de-abreu/)

Sinta-se à vontade para entrar em contato para dúvidas, sugestões ou colaborações!

</div>

**EN:**

<div align="center">

**Rodolfo M. F. Abreu**  
Software developer passionate about technology, continuous learning, and best programming practices. Always looking for new challenges and opportunities to collaborate on innovative projects.

[![GitHub](https://img.shields.io/badge/GitHub-rodolfomfabreu-black?style=for-the-badge&logo=github)](https://github.com/salamandery)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rodolfo%20Abreu-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/rodolfo-marques-ferreira-de-abreu/)

Feel free to get in touch for questions, suggestions, or collaborations!

</div>

---

<div align="center">
  <b>Feito com 💙 com React Native, Expo e TypeScript para apps móveis.<br/>
  Made with 💙 with React Native, Expo and TypeScript for mobile apps.</b>
</div>

---

<div align="center" id="english-version">
  <b>🇺🇸 English version above | <a href="#top">🇧🇷 Versão em português acima</a></b>
</div>