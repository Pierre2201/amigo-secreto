# Amigo secreto de Natal

Site para sortear amigo secreto, de um arquivo só (`index.html`), sem servidor e sem login.

**Site:** https://pierre2201.github.io/amigo-secreto/

## Como funciona

1. O organizador cria a festa: nome, tema (Havaianas, chocolate, livro, aleatório...), valor, data e os nomes de quem participa.
2. O sorteio é feito na hora, todo de uma vez. Ninguém tira a si mesmo e cada pessoa é tirada exatamente uma vez.
3. O resultado vai embaralhado dentro do link de convite. O organizador manda esse link no grupo.
4. Quem abre o link aceita o convite, digita o nome, escolhe uma das três caixinhas da árvore e descobre o seu amigo secreto.

Se mudar a lista de nomes, é preciso gerar um link novo.

## Com banco de dados (Firebase)

Quando `FIREBASE_CONFIG` está preenchido no `index.html`, o site passa a:

- salvar cada festa no Firestore (o link fica `#p-<id>`);
- deixar cada pessoa escrever e mudar o que quer ganhar, que aparece na hora para quem a tirou;
- mostrar ao organizador quem aceitou, recusou ou já descobriu (aba **Minhas festas**), com opções de liberar um nome, tirar ou adicionar pessoas e refazer o sorteio;
- ter uma **área do adm** com todas as festas.

Configuração no console do Firebase: ativar os logins **Anônimo** e **E-mail/senha**, autorizar o domínio `pierre2201.github.io`, criar o Firestore e publicar as regras de `firestore.rules`.

Sem a configuração, o site funciona no modo antigo, com o sorteio dentro do link.

Feito com carinho para o Natal de 2026.
