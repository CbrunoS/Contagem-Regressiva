# Contagem-Regressiva

Projeto simples criado para praticar **lógica de programação em JavaScript** e testar o uso do **Git via terminal**.

## 🧠 Descrição
O programa solicita ao usuário um número máximo e realiza uma contagem regressiva desse número até zero, exibindo os valores no console do navegador.

## 🚀 Tecnologias utilizadas
- HTML
- JavaScript
- Git
- GitHub

## 📌 Funcionamento
1. O usuário informa um número através de um `prompt`.
2. O programa inicia a contagem regressiva a partir desse número.
3. Os valores são exibidos no console do navegador.

## 💻 Código principal
```javascript
let numeroMaximo = Number(
    prompt("Digite um número máximo para iniciar a contagem regressiva:")
);

while (numeroMaximo >= 0) {
    console.log(numeroMaximo);
    numeroMaximo--;
}
grama com contagem regressiva
