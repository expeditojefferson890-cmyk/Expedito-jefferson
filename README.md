Olá! Eu sou Expedito Jefferson 

  Estudante de Informática
  Desenvolvedor em formação
  Interessado em Engenharia de Software, Desenvolvimento Web e Tecnologia.

Sou estudante do curso técnico de Informática e venho desenvolvendo minhas habilidades na construção de aplicações web e sistemas.

Gosto de aprender novas tecnologias, resolver problemas e transformar ideias em soluções práticas.

Meu objetivo é continuar evoluindo como desenvolvedor e construir projetos que gerem impacto real.



  Tecnologias e ferramentas

Frontend

- HTML
- CSS
- JavaScript
- React
- TypeScript
- Tailwind CSS

Backend e banco de dados

- Supabase
- PostgreSQL

Ferramentas

- Git
- GitHub
- Vite


  #  J.A.R.V.I.S. // HUD Mark VIII — Assistente Pessoal Multimodal

![Python](https://shields.io)
![OpenRouter](https://shields.io)
![Gmail API](https://shields.io)
![Platform](https://shields.io)

Um assistente pessoal inteligente inspirado no J.A.R.V.I.S., equipado com interface gráfica futurista (**HUD Mark VIII**), reconhecimento e síntese de voz, telemetria de hardware em tempo real, integração segura com o Gmail via OAuth 2.0 e automação local no Windows.

> <img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/16062cc3-0d72-4f66-b66c-e20fd2a30021" />



 Principais Funcionalidades

•  HUD Mark VIII & Telemetria em Tempo Real: Interface gráfica futurista com monitoramento contínuo de CPU, Memória RAM, Disco, Bateria e Clima local, acompanhada de um Arc Reactor dinâmico que reage visualmente aos estados do sistema (Standby, Ouvindo, Processando).
•  Interação Multimodal (Voz & Texto): Suporte a ativação por palavra-chave (wake word "Jarvis"), modo de escuta contínua e entrada híbrida por comandos de voz ou texto via Gemini Live / OpenRouter, com resposta falada em português usando voz neural (Antonio Neural).
•  Protocolos Rápidos de Rotina: Atalhos integrados na HUD para executar comandos instantâneos como Resumo do Dia, Ler E-mails, Notícias e Status do Sistema.
•  Gestão Inteligente do Gmail (OAuth 2.0): Leitura, busca, filtragem por assunto (vagas de emprego, cursos e notificações) e resumos em linguagem natural utilizando a API oficial do Google com autenticação segura e renovação automática de tokens.
•  Automação de Projetos & Workspace no Windows: Painel de comando integrado para acionar o Aider (desenvolvimento contínuo de sites e código assistido por IA) e o Open Interpreter (organização inteligente de arquivos e pastas no sistema).

---

##  Arquitetura do Projeto

```text
meu_jarvis-IA/
├── meu_projeto_ia/          # Módulo de desenvolvimento e automação de projetos (Aider)
├── meu_projeto_ia 02/       # Módulo de comunicação e integração com Gmail API
│   ├── autorizar_gmail.py   # Fluxo de autenticação inicial OAuth 2.0
│   ├── ler_emails.py        # Camada de acesso e filtragem via Gmail API
│   └── assistente_email.py  # Processamento de linguagem natural sobre e-mails
├── hud/                     # Interface gráfica Mark VIII e telemetria
├── tests/                   # Suíte de testes unitários (28+ testes automatizados)
├── .env.example             # Modelo de variáveis de ambiente
├── .gitignore               # Proteção contra vazamento de credenciais e tokens
└── requirements.txt         # Dependências do projeto
```

---

##  Tecnologias Utilizadas

* **Linguagem:** Python 3
* **Inteligência Artificial & LLM:** OpenRouter API, Google Gemini / Gemma, LiteLLM
* **APIs & Autenticação:** Google Gmail API (`google-api-python-client`, `google-auth-oauthlib`), OAuth 2.0
* **Áudio & Voz:** Reconhecimento de fala (STT) e Síntese de Voz Neural (TTS)
* **Sistema & Testes:** `psutil` (Telemetria), `unittest` / `pytest` (Mocking de serviços em memória)

---

##  Como Executar o Projeto

### 1. Pré-requisitos
* Python 3.10 ou superior instalado no Windows.
* Uma chave de API gratuita do [OpenRouter](https://openrouter.ai).
* Um projeto configurado no [Google Cloud Console](https://google.com) com a **Gmail API** ativada e credenciais OAuth 2.0 (`Desktop App`).

### 2. Instalação
Clone o repositório e instale as dependências:

```bash
git clone https://github.com
cd jarvis-hud
pip install -r requirements.txt
```

### 3. Configuração de Variáveis e Credenciais
1. Configure sua chave do OpenRouter nas variáveis de ambiente do sistema (ou em um arquivo `.env` baseado no `.env.example`):
   ```bash
   setx OPENROUTER_API_KEY "sua_chave_aqui"
   ```
2. Coloque o arquivo `credentials.json` baixado do Google Cloud dentro da pasta `meu_projeto_ia 02/`.
3. Execute o script de autorização uma única vez para gerar o `token.json`:
   ```bash
   python "meu_projeto_ia 02/autorizar_gmail.py"
   ```

### 4. Iniciando o Assistente
Execute o painel principal ou a interface HUD:
```bash
python [nome_do_arquivo_hud.py]
```



##  Segurança e Boas Práticas

* **Zero Credenciais no Repositório:** Os arquivos `credentials.json`, `token.json` e `.env` são estritamente ignorados pelo `.gitignore`.
* **Princípio do Menor Privilégio:** A migração de IMAP/Senha de Aplicativo para OAuth 2.0 garante acesso revogável, escopos granulares e renovação automática sem exposição de senhas.
* **Testes Isolados:** A bateria de testes utiliza serviços simulados (*mocks* em memória), permitindo validar filtros, decodificação de mensagens e tratamento de erros sem realizar chamadas reais à API durante o desenvolvimento.



##  Autor

Desenvolvido por **Expedito Jefferson** — [GitHub](https://github.com)


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/acf0a4dd-bcdb-4f6f-9c10-124cb85c5d4b" />


  Projetos

🐾 Patinhas — Plataforma Full-Stack de Gestão e Adoção Animal

Plataforma web desenvolvida para modernizar a gestão de uma ONG de proteção animal em Araripe-CE.

O sistema conecta adotantes, doadores e voluntários, centralizando processos de adoção, gerenciamento de animais e controle de doações.

Principais funcionalidades:

- Sistema de autenticação de usuários.
- Gerenciamento de animais e solicitações de adoção.
- Controle e validação de doações.
- Painel administrativo.
- Controle de permissões e políticas de segurança (RLS).
- Armazenamento de imagens e documentos.

Tecnologias: React, TypeScript, Vite, Tailwind CSS, Supabase e PostgreSQL.

FOTOS :
<img width="1846" height="947" alt="image" src="https://github.com/user-attachments/assets/16806a73-bdfb-45db-8c17-17d5bf557168" />
<img width="1810" height="926" alt="image" src="https://github.com/user-attachments/assets/4612a976-bebb-482e-9680-74ce06080391" />
<img width="607" height="727" alt="image" src="https://github.com/user-attachments/assets/6f360024-507a-45e6-9d2d-64585dae8b3e" />


🔗 Acesse o projeto: https://patinhas-ong-01.vercel.app


## 🚀 Projeto em Destaque

### 🛒 Praça Marketplace — Plataforma Multi-Lojista Regional
Marketplace completo desenvolvido com foco em comércio regional, arquitetura multi-tenant, controle de acesso hierárquico e segurança aplicada diretamente no banco de dados.

- **Demonstração ao vivo:** [Acessar Praça Marketplace](lojas-orpin.vercel.app)
- **Tecnologias:** React, TypeScript, Tailwind CSS, Vite, Supabase (PostgreSQL, Auth, Storage, RPCs e RLS) e Deploy contínuo na Vercel.
- **Principais Funcionalidades & Arquitetura:**
  - **Governança e Hierarquia (RBAC):** Separação real de permissões entre **Admin Master** (auditoria e aprovação de novas lojas), **Dono da Loja** (gestão de catálogo, estoque e equipe), **Gerente** e **Cliente**, blindada via Row Level Security (RLS) e triggers no PostgreSQL.
  - **Integridade de Dados & Segurança:** Autenticação com verificação por código (OTP), validação matemática de CPF/CNPJ, consulta oficial de CEP para cálculo de frete no servidor, bloqueio contra escalada de privilégios e conformidade com LGPD (exclusão completa de conta).
  - **Fluxo Comercial & Mídia:** Cadastro de produtos com upload de imagens em nuvem (Supabase Storage), controle de estoque por variações, avaliações exclusivas de compra verificada e checkout via Pix Direto.
]
💡 Sobre o Catálogo ao Vivo (Zero Dados Fictícios):
Esta plataforma opera em ambiente real de produção (sem produtos simulados ou dados hardcoded). Por ainda não possuir lojistas comerciais ativos cadastrados, a vitrine inicia limpa.
Quer testar na prática? Crie uma conta gratuita, solicite a abertura de uma loja em "Quero vender na Praça" (ou teste o fluxo de compra, carrinho, cálculo oficial de CEP e checkout via Pix).
<img width="1817" height="871" alt="image" src="https://github.com/user-attachments/assets/c1a7924d-4ae7-44c0-a27a-08ebd16f76a6" />




  EduLoc — Sistema de Gerenciamento Acadêmico

Sistema acadêmico desenvolvido em equipe para gerenciamento e reserva de equipamentos escolares.

O projeto tem como objetivo facilitar a organização e o controle dos recursos disponíveis no ambiente escolar.

Objetivo: aplicar conhecimentos de programação e desenvolvimento de sistemas na construção de uma solução prática.

 Objetivos

- Evoluir minhas habilidades em programação.
- Aprimorar meus conhecimentos em desenvolvimento de software.
- Construir aplicações que resolvam problemas reais.
- Aprender novas tecnologias e boas práticas.
- Ingressar profissionalmente na área de tecnologia.

  Sempre aprendendo

Acredito que cada projeto é uma oportunidade de aprender, experimentar e evoluir como desenvolvedor.

Sempre aprendendo e construindo algo novo! 


Desenvolvido por Expedito Jefferson.
