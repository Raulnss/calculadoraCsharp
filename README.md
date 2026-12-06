# 🧮 Calculadora em C# — Windows Forms

Uma calculadora desktop desenvolvida em **C#** utilizando **Windows Forms**, com interface gráfica interativa, botões dedicados para entrada de valores e diversas operações matemáticas.

O projeto permite realizar cálculos através de botões numéricos e operadores, além de oferecer funcionalidades avançadas como potenciação, radiciação, porcentagem e resolução completa de equações do segundo grau.

---

## 📚 Sobre o Projeto

Este projeto consiste em uma calculadora desktop desenvolvida com **C#** e **Windows Forms**, proporcionando uma experiência visual e intuitiva sem a necessidade de digitar comandos diretamente no terminal.

A aplicação foi criada como exercício prático de evolução na linguagem, explorando a construção de interfaces gráficas, programação orientada a eventos e implementação de operações matemáticas.

Além das operações aritméticas tradicionais, o sistema conta com uma segunda janela dedicada exclusivamente ao cálculo de equações do segundo grau utilizando a **fórmula de Bhaskara**.

---

## ⚙️ Funcionalidades

### ➕ Operações Básicas

| Operador | Operação |
| :---: | :--- |
| `+` | Adição |
| `-` | Subtração |
| `*` | Multiplicação |
| `/` | Divisão |
| `%` | Resto da divisão (módulo) |

### 📐 Operações Avançadas

| Operação | Descrição |
| :---: | :--- |
| `x²` | Elevação de um número ao quadrado |
| `√` | Cálculo de raiz quadrada |
| `^` | Potenciação com expoente definido pelo usuário |
| `ⁿ√` | Cálculo de raiz com índice definido pelo usuário |
| `%` | Cálculo de porcentagem |

### 📊 Equações do Segundo Grau (Bhaskara)
A aplicação possui uma segunda janela específica para resolver equações quadráticas (ax² + bx + c = 0):

1. O usuário informa os coeficientes **A**, **B** e **C**.
2. O sistema calcula o discriminante (**Delta**: Δ = b² - 4ac).
3. Determina e exibe as raízes reais conforme o resultado de Delta:
   - **Δ < 0**: A equação não possui raízes reais.
   - **Δ = 0**: A equação possui uma única raiz real.
   - **Δ > 0**: A equação possui duas raízes reais distintas.

---

## 🖥️ Interface da Aplicação

A interface gráfica foi construída com componentes do **Windows Forms**, permitindo interação completa via mouse ou teclado:

- Botões numéricos de `0` a `9`;
- Botões para seleção de operações matemáticas básicas e avançadas;
- Visor (campo de exibição) dos números digitados e resultados;
- Botão para executar os cálculos (`=`);
- Botão para limpar a operação atual;
- Botão de acesso à janela adicional para equações do segundo grau.

---

## 🛠️ Tecnologias Utilizadas

- **C#**: Linguagem utilizada para implementar toda a lógica e as operações matemáticas.
- **Windows Forms**: Framework utilizado para desenvolver a interface gráfica desktop.
- **.NET Framework**: Plataforma utilizada para compilação e execução da aplicação.
- **Visual Studio**: Ambiente de desenvolvimento integrado (IDE) utilizado na construção do projeto.

---

## 🏗️ Estrutura do Projeto

```text
📁 calculadoraCsharp/
│
├── 📁 img/                       # Recursos visuais e ícones utilizados na interface
├── 📁 Properties/                # Configurações e metadados do assembly do projeto
│
├── 📄 Program.cs                 # Ponto de entrada e inicialização da aplicação
├── 📄 Form1.cs                   # Lógica e eventos da calculadora principal
├── 📄 Form1.Designer.cs          # Definição dos componentes visuais do Form1
├── 📄 Form1.resx                 # Recursos e propriedades visuais do Form1
├── 📄 Form2.cs                   # Lógica da resolução de equações do 2º grau
├── 📄 Form2.Designer.cs          # Definição dos componentes visuais do Form2
├── 📄 Form2.resx                 # Recursos e propriedades visuais do Form2
├── 📄 App.config                 # Configurações de execução e versão do .NET Framework
├── 📄 WindowsFormsApp2.csproj    # Arquivo de configuração e dependências do projeto
└── 📄 README.md                  # Documentação do repositório
```

### Descrição dos Arquivos Principais

| Arquivo | Responsabilidade |
| :--- | :--- |
| `Program.cs` | Inicialização da aplicação e abertura da janela principal (`Form1`). |
| `Form1.cs` | Implementação das operações aritméticas, avançadas e controle de eventos dos botões. |
| `Form1.Designer.cs` | Estruturação e posicionamento dos componentes visuais da calculadora. |
| `Form2.cs` | Implementação do cálculo de Delta e das raízes pela fórmula de Bhaskara. |
| `Form2.Designer.cs` | Estruturação dos campos e botões da janela de equações do 2º grau. |
| `WindowsFormsApp2.csproj` | Gerenciamento das referências e configurações de compilação do projeto C#. |

---

## ▶️ Como Executar

### Pré-requisitos
- Sistema operacional **Windows**.
- **Visual Studio** (com suporte ao desenvolvimento desktop **.NET Framework** / Windows Forms).

### Passo a passo

1. **Clone este repositório:**
```bash
git clone https://github.com/Raulnss/calculadoraCsharp.git
```

2. **Entre na pasta do projeto:**
```bash
cd calculadoraCsharp
```

3. **Abra e execute no Visual Studio:**
   - Abra o arquivo `WindowsFormsApp2.csproj` no **Visual Studio**.
   - Aguarde o carregamento das configurações do projeto.
   - Pressione **F5** (ou clique em **Iniciar**) para compilar e abrir a calculadora.
   - Utilize os botões da interface para realizar as operações desejadas.

> **Observação:** Por utilizar Windows Forms e a arquitetura tradicional do .NET Framework, a execução nativa é destinada ao ambiente Windows.

---

## 📖 Conceitos Praticados

Durante o desenvolvimento deste projeto, foram explorados diversos conceitos da programação em C#:

- Programação orientada a eventos;
- Criação e manipulação de interfaces gráficas desktop;
- Utilização de componentes **Windows Forms**;
- Declaração e manipulação de variáveis;
- Tipos de dados numéricos (`double`) e textuais (`string`);
- Conversão de dados com `double.Parse()`;
- Estruturas condicionais (`if`, `else if` e `else`);
- Manipulação de eventos de clique (`Click`);
- Utilização de classes e métodos;
- Navegação e manipulação de múltiplas janelas (`Forms`);
- Operações matemáticas com a classe nativa `Math` (`Math.Pow()` e `Math.Sqrt()`).

---

## 🎯 Objetivo

O objetivo deste projeto foi aprofundar os conhecimentos em **C#** por meio da criação de uma aplicação com interface gráfica completa.

A calculadora representa um passo de evolução em relação aos primeiros projetos desenvolvidos em linha de comando (`calculadoraCsharpDeComandLine`), introduzindo conceitos de interação visual, organização de múltiplos formulários e implementação de funcionalidades matemáticas mais elaboradas.

---

## 👨‍💻 Autor

**Raul Nunes Santos de Sousa (Raulnss)**  
Estudante e desenvolvedor em constante aprendizado.

[![GitHub](https://img.shields.io/badge/GitHub-Raulnss-181717?style=for-the-badge&logo=github)](https://github.com/Raulnss)

<br/>

<p align="center">
  <em>Desenvolvido como projeto de estudos em C# e Windows Forms.</em>
</p>
