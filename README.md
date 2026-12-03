> ## Projeto descontinuado
>
> Aplicativo **React Native 0.63 + Expo SDK 42** de 2021, sem uso ativo. O README
> abaixo é o original e continua valendo para quem quiser rodar localmente.
>
> - O backend configurado em `.env` é a **API local de desenvolvimento**
>   (`http://localhost:3333`). O app nunca foi distribuído em loja (`versionCode 1`),
>   portanto não há usuários expostos às vulnerabilidades das dependências.
> - **Não tente atualizar as dependências deste repositório.** O `npm audit` acusa
>   ~97 vulnerabilidades de produção, 17 delas `critical`, e **todas as críticas são
>   a própria plataforma**: `expo` (exigiria 58), `react-native` (exigiria 0.88) e o
>   toolchain `@react-native-community/cli`. Não existe correção por bump de pacote.
> - O `metro.config.js` deste repositório é o original: a versão atual do `axios`
>   (0.21.1) é compatível com o Metro 0.59. Subir o `axios` para a 1.x exige
>   acrescentar `cjs` em `resolver.sourceExts`, senão o bundle falha ao resolver
>   `dist/browser/axios.cjs`.
> - **Para reativar:** gerar um projeto novo com o Expo SDK atual e portar `src/`.
>   Consertar esta árvore sai mais caro do que reescrever sobre uma base atual.

# Como inicializar o projeto?

Para iniciar o projeto você precisa instalar o aplicativo Expo no seu celular.

Dentro da pasta SafiraFront, rode o comando:

```
yarn web
```

Quando você rodar esse comando o projeto irá iniciar no seu navegador.
No seu terminal terá um QR Code, esse QR Code dá acesso ao site dentro do aplicativo Expo.
