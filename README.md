<p align="center">
  <img src="banner.svg" width="100%" alt="WR Mestre de Obras"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.0-1F2B7B?style=for-the-badge&logo=php&logoColor=FF5F13"/>
  <img src="https://img.shields.io/badge/Laravel-9-1F2B7B?style=for-the-badge&logo=laravel&logoColor=FF5F13"/>
  <img src="https://img.shields.io/badge/MySQL-1F2B7B?style=for-the-badge&logo=mysql&logoColor=FF5F13"/>
  <img src="https://img.shields.io/badge/Bootstrap-1F2B7B?style=for-the-badge&logo=bootstrap&logoColor=FF5F13"/>
</p>

---

## <img src="https://img.shields.io/badge/-%20-FF5F13?style=flat-square" height="15" align="absmiddle"/> Sobre o projeto

O **WR Mestre de Obras** é uma aplicação web para uma empresa de construção civil, desenvolvida em **Laravel**, do front-end ao banco de dados. Ela reúne o site institucional, com serviços e portfólio de obras, e um painel administrativo para gerenciar **clientes, contratos, projetos e equipes**.

---

## <img src="https://img.shields.io/badge/-%20-FF5F13?style=flat-square" height="15" align="absmiddle"/> Funcionalidades

**Site institucional**
- Páginas de início, serviços, sobre e portfólio
- Formulário de contato com registro no banco de dados

**Painel administrativo**
- Cadastro, edição e desativação de funcionários
- Gestão de clientes, com lista de clientes ativos
- Gestão de contratos, com lista de contratos ativos
- Gestão de projetos, com lista de projetos ativos
- Indicadores resumidos no painel inicial

**Recursos técnicos**
- Autenticação com controle de acesso por perfil via middleware
- Registro de log de acessos
- Painel dedicado ao cliente

---

## <img src="https://img.shields.io/badge/-%20-FF5F13?style=flat-square" height="15" align="absmiddle"/> Identidade visual

| Cor | Hex | Uso |
|:---:|:---:|:---|
| <img src="https://img.shields.io/badge/-%20%20%20%20%20%20-FF5F13?style=flat-square"/> | `#FF5F13` | Cor principal (destaques, botões) |
| <img src="https://img.shields.io/badge/-%20%20%20%20%20%20-1F2B7B?style=flat-square"/> | `#1F2B7B` | Cor secundária (seções escuras) |
| <img src="https://img.shields.io/badge/-%20%20%20%20%20%20-00235B?style=flat-square"/> | `#00235B` | Variação escura |
| <img src="https://img.shields.io/badge/-%20%20%20%20%20%20-F9F9FF?style=flat-square"/> | `#F9F9FF` | Fundos claros |

**Tipografia:** Barlow e Teko

---

## <img src="https://img.shields.io/badge/-%20-FF5F13?style=flat-square" height="15" align="absmiddle"/> Como executar

**Pré-requisitos:** PHP 8.0+, Composer e MySQL.

```bash
# Clonar o repositório
git clone https://github.com/GustavoHermogenes/WrMestreObras.git
cd WrMestreObras/WrObras

# Instalar as dependências
composer install

# Configurar o ambiente
cp .env.example .env
php artisan key:generate
# Ajuste as credenciais do banco de dados no arquivo .env

# Criar as tabelas
php artisan migrate

# Iniciar o servidor
php artisan serve
```

A aplicação estará disponível em `http://localhost:8000`.

---

## <img src="https://img.shields.io/badge/-%20-FF5F13?style=flat-square" height="15" align="absmiddle"/> Autor

<p>
  <b>Gustavo Hermogenes</b> — Desenvolvedor Full Stack<br/><br/>
  <a href="https://github.com/GustavoHermogenes" target="_blank"><img src="https://img.shields.io/badge/GitHub-1F2B7B?style=for-the-badge&logo=github&logoColor=FF5F13"/></a>
  <a href="https://www.linkedin.com/in/gustavohermogenes/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-1F2B7B?style=for-the-badge&logo=linkedin&logoColor=FF5F13"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF5F13,100:1F2B7B&height=100&section=footer" width="100%"/>
</p>
