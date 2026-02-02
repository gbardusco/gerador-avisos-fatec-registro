# 📝 Gerador de Mockups - Fatec Registro

Este é um projeto de ferramenta interna desenvolvida para facilitar a criação de avisos e comunicados visuais destinados aos professores da **Fatec Registro**. A ferramenta gera imagens *pixel-perfect* respeitando a identidade visual do **Centro Paula Souza (CPS)** e do **Governo do Estado de São Paulo**.

## 🚀 Funcionalidades

* **Ajuste Dinâmico:** O tamanho da imagem gerada adapta-se automaticamente à quantidade de texto inserida.
* **Identidade Visual Oficial:** Estrutura baseada no Manual de Identidade Visual do CPS (2024).
* **Gestão de Marcas:** Possibilidade de fazer upload de logótipos personalizados (Fatec, CPS, Governo SP) em formato PNG.
* **Editor Rich Text:** Ferramentas de formatação para negrito, listas e aplicação da cor institucional (Vermelho Fatec).
* **Exportação Dupla:**
* **PNG:** Exportação de alta fidelidade para partilha em redes sociais ou WhatsApp (via `html2canvas`).
* **PDF:** Impressão limpa via browser, ocultando controlos e focando apenas no mockup.



## 🛠️ Tecnologias Utilizadas

* **HTML5 / CSS3** (com animações de transição).
* **Tailwind CSS:** Para estilização rápida e responsiva.
* **Google Fonts (Inter):** Tipografia padrão sugerida para materiais institucionais modernos.
* **html2canvas:** Biblioteca JavaScript para conversão de DOM em imagem.

## 📋 Como Utilizar

1. **Abrir o Ficheiro:** Abra o ficheiro `.html` em qualquer navegador moderno.
2. **Configurar Marcas:** No painel esquerdo, clique nos slots de imagem para fazer o upload dos logótipos oficiais em PNG (preferencialmente com fundo transparente).
3. **Redigir o Aviso:**
* Insira o título do comunicado.
* Utilize o editor para formatar o corpo do texto.


4. **Exportar:**
* Clique em **"Exportar PNG"** para descarregar a imagem para partilha digital.
* Clique em **"Imprimir PDF"** para gerar uma versão de impressão ou documento oficial.



## 📐 Especificações Técnicas (Manual de Marca)

O gerador foi configurado para respeitar os seguintes parâmetros do manual:

* **Cor Institucional:** `#B11116` (Vermelho Fatec).
* **Tipografia:** Família *Inter*, com pesos variando entre 400 (corpo) e 800 (títulos).
* **Hierarquia:** Cabeçalho reservado para heráldica e logótipos, corpo para mensagens e rodapé para identificação da unidade.

## 📂 Estrutura do Projeto

```text
.
├── gerador.html        # Ficheiro principal contendo a lógica e interface
└── README.md           # Documentação do projeto

```

## 👨‍💻 Contexto de Desenvolvimento

Este projeto foi idealizado para auxiliar as demandas de infraestrutura e comunicação interna da **Fatec Registro**, permitindo que avisos de laboratórios, prazos académicos e comunicados de diretoria mantenham um padrão visual profissional e unificado.
