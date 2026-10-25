# Gestão de Pacientes e Agendamentos — React Native

Projeto acadêmico mobile desenvolvido com **React Native, Expo e TypeScript**, com telas organizadas para demonstrar fluxos de pacientes e consultas.

## Funcionalidades e telas presentes no código

A aplicação está localizada em `imepac-gustavo/` e contém telas e componentes para:

- Login, cadastro e perfil.
- Dashboard e navegação.
- Listagem e formulário de pacientes.
- Agendamento, formulário de agendamento e visualização de consultas.
- Estado de pacientes organizado em `src/contexts/PacienteContext.tsx`.

A existência dessas telas no repositório não significa que todos os fluxos tenham backend ou persistência de produção.

## Tecnologias identificadas

- React Native e Expo SDK 54
- TypeScript e React Navigation
- AsyncStorage (dependência declarada)
- React Native Web (dependência declarada)

## Executar localmente

O projeto Expo **não está na raiz do repositório**. Entre na pasta da aplicação antes de instalar as dependências:

```bash
git clone https://github.com/gusty22/Projeto-React-Native.git
cd Projeto-React-Native/imepac-gustavo
npm ci
npm start
```

Para execução específica:

```bash
npm run android
npm run web
```

O uso no celular pode exigir o aplicativo Expo Go e configuração de rede adequada. O modo túnel pode ser uma alternativa:

```bash
npx expo start --tunnel
```

## Estrutura

```text
imepac-gustavo/
├── App.tsx
├── package.json
└── src/
    ├── components/
    ├── contexts/PacienteContext.tsx
    ├── global/
    ├── pages/
    └── utils/
```

## Observações

Este projeto foi desenvolvido como exercício de desenvolvimento mobile. Não foi realizada validação ponta a ponta nem auditoria de armazenamento e autenticação para uso com dados de saúde reais.
