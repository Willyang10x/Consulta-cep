<img width="1852" height="949" alt="image" src="https://github.com/user-attachments/assets/cd982e1b-9e2b-4145-9d1e-48b69948cdf3" />

# 📍 Consulta de CEP

Aplicação web full-stack desenvolvida para consulta rápida e precisa de endereços no Brasil a partir do Código de Endereçamento Postal (CEP), contando com backend em Node.js e interface moderna responsiva.

## ✨ Funcionalidades

- **Busca Instantânea:** Consulta de logradouro, bairro, cidade e UF a partir de um CEP válido.
- **Máscara e Validação:** Formatação automática (`00000-000`) e tratamento de erros para CEPs inválidos ou inexistentes.
- **Interface Moderna:** Layout responsivo com estética *Dark Mode*, indicadores de carregamento e organização visual em cards.
- **Arquitetura Organizada:** Separação clara entre rotas no servidor (`router.js`) e arquivos estáticos no cliente (`public/`).

## 🛠️ Tecnologias Utilizadas

- **Back-end:** Node.js, Express.js
- **Front-end:** HTML5, CSS3, JavaScript (Vanilla)
- **Consumo de API:** Integração com serviço de consulta de CEP (ex: ViaCEP)

## 📁 Estrutura do Projeto

```text
consulta-cep/
├── public/
│   ├── index.html      # Estrutura principal da interface
│   ├── script.js       # Lógica do front-end, eventos e requisições
│   └── style.css       # Estilização e layout responsivo
├── .gitignore          # Arquivos e pastas ignorados pelo Git
├── app.js              # Configuração e inicialização do servidor Node.js
├── package.json        # Dependências e metadados do projeto
├── package-lock.json   # Controle de versões das dependências
└── router.js           # Definição das rotas da aplicação
```

## 🚀 Como Executar o Projeto

### Pré-requisitos

Certifique-se de ter o [Node.js](https://nodejs.org/) instalado em sua máquina.

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Willyang10x/consulta-cep.git
   cd consulta-cep
   ```

2. **Instale as dependências:**
   ```bash
   npm install
   ```

3. **Inicie o servidor:**
   ```bash
   node app.js
   ```
   *(Caso tenha configurado um script no `package.json`, você também pode usar `npm start` ou `npm run dev`)*

4. **Acesse no navegador:**
   Abra `http://localhost:3000` *(ou a porta configurada no seu `app.js`)*.

## 👨‍💻 Autor

Desenvolvido por **Willyan Gabriel**  
- GitHub: [@Willyang10x](https://github.com/Willyang10x)
- Portfólio: [dev-willyan.site](https://dev-willyan.site)
