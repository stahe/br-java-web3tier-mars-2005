# Arquiteturas web de três camadas e arquiteturas MVC com Struts, Spring e Java

🔗 **Documento relacionado:**
[Arquiteturas de três camadas e arquiteturas MVC com Struts, Spring e Java](https://stahe.github.io/br-java-web3tier-mars-2005/)

---

## 📘 Introdução

Este repositório contém o conteúdo de dois artigos publicados no Developpez.com entre março e julho de 2005.
Eles abordam as arquiteturas web em Java a partir de uma abordagem pedagógica e passo a passo:

1. **Spring IoC**
   Introdução à **Inversão de Controle (IoC)**, também conhecida como **Injeção de Dependências (DI)**, com base no framework Spring.

2. **Três exemplos de arquiteturas web de três camadas**
   Apresentação de uma aplicação web simplificada para o gerenciamento de compras online, implementada de acordo com uma arquitetura **MVC (Model–View–Controller)** e desenvolvida em três variantes técnicas.

---

## 🏗️ Arquiteturas abordadas

A aplicação de exemplo está estruturada de acordo com uma arquitetura **de três camadas**:

* **Camada de visualização (View)**
* **Lógica de negócios (Business Logic)**
* **Camada de dados (Data Access)**

O modelo **MVC** foi implementado de três maneiras diferentes:

### 1️⃣ Servlet + JSP

* Um **servlet controlador**
* **Páginas JSP** para as visualizações
* Arquitetura MVC manual

### 2️⃣ Struts

* Implementação MVC baseada no framework **Struts**
* Centralização do controle por meio do `ActionServlet`
* Mapeamento declarativo de ações

### 3️⃣ Spring MVC

* Uso do framework **Spring MVC**
* Integração com o contêiner IoC do Spring
* Configuração voltada para a injeção de dependências

---

## 🎯 Objetivos de aprendizagem

* Compreender o princípio da **arquitetura de três camadas**
* Dominar o **modelo MVC em um ambiente web Java**
* Familiarizar-se com a **Inversão de Controle (IoC)** e a injeção de dependências
* Comparar diferentes abordagens de implementação do MVC
* Compreender as vantagens dos frameworks em relação a uma implementação manual

---

## 🧩 Tecnologias utilizadas

* Java
* Servlets
* JSP
* Struts
* Spring Framework
* Spring MVC

---

## 📚 Público-alvo

Este material destina-se a:

* Desenvolvedores Java que desejam compreender as arquiteturas web clássicas
* Qualquer pessoa que queira comparar o MVC “manual” com o MVC por meio de um framework

---

## 🏷️ Contexto histórico

Esses artigos datam de 2005 e refletem o estado da arte no campo do desenvolvimento web em Java naquela época.

