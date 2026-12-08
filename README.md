# Sistema de Hotelaria — Grand Plaza

Sistema web de gerenciamento hoteleiro desenvolvido para o **Hotel Grand Plaza**, com o objetivo de centralizar informações e apoiar as rotinas de administração de um hotel.

O projeto foi desenvolvido em equipe como atividade acadêmica da disciplina de **Programação Web**, passando pelas etapas de planejamento, modelagem, implementação e integração com banco de dados.

## Demonstração

A aplicação está publicada na Vercel:

**[Acessar o Sistema de Hotelaria — Grand Plaza](https://sistema-hotelaria-phi.vercel.app/)**

> O acesso às áreas internas depende de uma conta autenticada e de um perfil cadastrado no Supabase.

## Funcionalidades

### Dashboard
- Visão geral da situação dos quartos.
- Indicadores de ocupação e disponibilidade.
- Acompanhamento de reservas, check-ins e check-outs do dia.
- Resumo da receita diária registrada.
- Gráfico histórico de ocupação com seleção de período.

### Reservas
- Consulta de disponibilidade de quartos por período.
- Cadastro e consulta de reservas.
- Associação entre hóspedes e quartos.
- Cálculo de diárias e valores da hospedagem.
- Acompanhamento dos status das reservas.

### Hóspedes
- Cadastro e consulta de hóspedes.
- Armazenamento de informações cadastrais.
- Registro de acompanhantes vinculados ao hóspede.

### Quartos
- Cadastro e consulta de quartos.
- Informações como número, tipo, andar, capacidade e valor da diária.
- Acompanhamento da situação: livre, ocupado, reservado ou em manutenção.

### Financeiro
- Registro e acompanhamento de receitas e despesas.
- Organização por categorias.
- Consulta de movimentações e indicadores financeiros.

### Relatórios e acompanhamento
- Visualização de indicadores operacionais.
- Consulta de informações de acompanhamento, como solicitações, reclamações, ocorrências e sincronizações.

### Conta e acesso
- Autenticação integrada ao Supabase.
- Área de perfil do usuário.
- Controle de acesso conforme o perfil cadastrado (administrador ou colaborador).

## Tecnologias utilizadas

| Tecnologia | Utilização |
| --- | --- |
| [Next.js 16](https://nextjs.org/) | Framework da aplicação e rotas de API |
| [React 19](https://react.dev/) | Construção das interfaces |
| JavaScript | Lógica da aplicação |
| [Tailwind CSS 4](https://tailwindcss.com/) | Estilização |
| [Supabase](https://supabase.com/) | Banco de dados e autenticação |
| [Vercel](https://vercel.com/) | Hospedagem e publicação |

## Executar localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) instalado.
- npm (incluído na instalação do Node.js).
- Projeto configurado no Supabase.

### 1. Clonar o repositório

```bash
git clone https://github.com/j0ao1220/sistema-hotelaria.git
cd sistema-hotelaria
```

### 2. Instalar as dependências

```bash
npm install
```

### 3. Configurar as variáveis de ambiente

Crie um arquivo chamado `.env.local` na raiz do projeto e adicione as credenciais do seu projeto Supabase:

```env
NEXT_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sua_chave_publicavel
```

Substitua os valores de exemplo pelos dados disponíveis nas configurações do seu projeto Supabase. **Não compartilhe credenciais privadas nem envie o arquivo `.env.local` para o Git.**

### 4. Iniciar o servidor de desenvolvimento

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no navegador.

### 5. Gerar a versão de produção

Para verificar a compilação de produção:

```bash
npm run build
npm run start
```

## Estrutura geral

```
src/
└── app/
    ├── (sistema)/
    │   ├── dashboard/
    │   ├── financeiro/
    │   ├── hospedes/
    │   ├── quartos/
    │   ├── relatorios/
    │   ├── reservas/
    │   ├── configuracoes/
    │   ├── meu-perfil/
    │   └── suporte/
    ├── api/
    │   ├── dashboard/
    │   ├── hospedes/
    │   ├── quartos/
    │   ├── relatorios/
    │   └── reservas/
    └── lib/
        └── supabase/
            ├── auth.js
            ├── client.js
            └── server.js
```

A estrutura pode evoluir conforme a manutenção do projeto.

## Equipe

Projeto acadêmico desenvolvido pela equipe **Kernel**:

- Yuri Santana
- Thalya Hadassa
- Marcos Amûtaria
- João Gabriel
- Ákilla
- Débora

## Observações

Este projeto foi desenvolvido com finalidade acadêmica e demonstração de funcionalidades de gerenciamento hoteleiro. A disponibilidade de cada recurso depende da configuração do banco de dados e das permissões cadastradas no Supabase.

---

**Repositório:** [j0ao1220/sistema-hotelaria](https://github.com/j0ao1220/sistema-hotelaria)
