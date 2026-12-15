# Expedito-jefferson

 
Olá! Eu sou Jefferson 

 Estudante de Informática  
 Desenvolvedor em formação  
 Interessado em Engenharia de Software, Desenvolvimento Web e Tecnologia.

 Sobre mim

Sou estudante do curso técnico de Informática e estou desenvolvendo minhas habilidades em programação, desenvolvimento de sistemas e tecnologia.

Gosto de aprender coisas novas, resolver problemas e transformar ideias em projetos.

 Tecnologias e ferramentas

- Git e GitHub
- HTML
- CSS
- JavaScript
- Banco de dados
- Desenvolvimento de sistemas

 Projetos

 Patinhas
Plataforma voltada à adoção animal, doações e apoio a organizações de proteção animal. Projeto em desenvolvimento.

# 🐾 Patinhas — Plataforma Full-Stack de Gestão e Adoção Animal

Aplicação web completa desenvolvida para modernizar a operação de uma ONG de proteção animal em **Araripe - CE**, conectando adotantes, doadores e voluntários à diretoria através de um fluxo seguro, auditável e com **custo zero de infraestrutura**.

  **Acesse em produção:** [patinhas-ong-01.vercel.app](https://patinhas-ong-01.vercel.app)

---

##  Problema Resolvido & Regras de Negócio
ONGs locais costumam perder adoções e transparência financeira por dependerem de planilhas manuais e redes sociais descentralizadas. O sistema resolve isso com regras reais de produção:
- **Trava Antifraude em Doações:** Doações via Pix nascem como `aguardando_confirmacao` e só entram nos indicadores públicos após conferência manual e aprovação no painel administrativo.
- **Fluxo de Adoção Responsável:** Aprovar uma solicitação inicia a triagem presencial sem marcar o animal como adotado prematuramente.
- **Auditoria e Controle de Acesso (RBAC):** Novos cadastros nascem como usuários comuns (`user`); apenas administradores existentes promovem outros gestores, com histórico gravado em tabela de auditoria.
- **Conformidade com a LGPD:** Dados pessoais e comprovantes ficam isolados em buckets privados e protegidos por políticas de banco.

---

##  Stack & Decisões de Arquitetura
- **Frontend:** React 18, TypeScript, Vite e Tailwind CSS (SPA responsiva *mobile-first*).
- **Backend & Banco de Dados (BaaS / Serverless):** Supabase com **PostgreSQL**, utilizando **Views SQL** para consolidação performática de métricas em tempo real.
- **Autenticação & Segurança:** Supabase Auth (**JWT**), **Row Level Security (RLS)** aplicado em todas as tabelas e variáveis de ambiente isoladas.
- **Storage:** Gerenciamento separado de buckets públicos (fotos de animais/campanhas) e privados (comprovantes financeiros).
- **CI/CD & Hospedagem:** GitHub + Vercel com build automatizado e SSL.

---

## 📂 Estrutura Principal
```text
src/
 ├── components/   # Componentes reutilizáveis, layouts públicos e painéis
 ├── contexts/     # Gerenciamento de sessão, perfil e permissões (AuthContext)
 ├── hooks/        # Hooks customizados para consumo seguro de dados
 ├── lib/          # Cliente Supabase, tratamento de erros e validações
 └── pages/        # Rotas públicas, Área do Usuário (/minha-area) e Painel Admin (/admin)
supabase/          # Migrations SQL, Views e políticas RLS
```

---

    Autor
Desenvolvido por **Expedito Jefferson** —

FOTOS :
<img width="1846" height="947" alt="image" src="https://github.com/user-attachments/assets/16806a73-bdfb-45db-8c17-17d5bf557168" />
<img width="1810" height="926" alt="image" src="https://github.com/user-attachments/assets/4612a976-bebb-482e-9680-74ce06080391" />
<img width="607" height="727" alt="image" src="https://github.com/user-attachments/assets/6f360024-507a-45e6-9d2d-64585dae8b3e" />









 EduLoc
Sistema acadêmico de gerenciamento e reserva de equipamentos escolares, desenvolvido em equipe.

 Objetivos

- Evoluir minhas habilidades em programação.
- Aprimorar meus conhecimentos em desenvolvimento de software.
- Construir projetos que resolvam problemas reais.
- Ingressar na área de tecnologia.


 Sempre aprendendo e construindo algo novo.
