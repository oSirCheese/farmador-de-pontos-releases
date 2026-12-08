# Farmador de pontos: versões

Aqui ficam só os instaladores do Farmador (sem código). O Farmador aberto confere este repositório a cada 2 minutos e instala sozinho a versão mais nova.

---

# Como instalar (passo a passo)

Leva uns 10 minutos e só precisa ser feito **uma vez**.

**Você precisa de:**
- Um PC com **Windows 10 ou 11**
- Uma conta na **Kick**
- O **celular** (pra ligar a segurança da Kick no passo 4)

> As telas da Kick nas imagens são desenhos simplificados. No site de verdade elas podem estar um pouco diferentes (às vezes em inglês), mas os botões são os mesmos.

---

## 1. Baixe o instalador

👉 **[Clique aqui pra baixar o instalador](https://github.com/oSirCheese/farmador-de-pontos-releases/releases/latest/download/instalar-farmador.exe)** 👈

Ou abra **[a página da versão mais nova](https://github.com/oSirCheese/farmador-de-pontos-releases/releases/latest)** e clique em **`instalar-farmador.exe`**.

⚠️ **Não** clique em "Source code". Esses arquivos não servem pra nada.

![Baixar o instalador](tutorial/01-baixar.png)

Se o navegador perguntar se quer manter o arquivo, clique em **Manter**.

## 2. Abra o instalador

Abra a pasta **Downloads** e dê dois cliques no **instalar-farmador.exe**.

Se aparecer uma tela azul dizendo **"O Windows protegeu o computador"**, não se assuste. Isso acontece com todo programa pequeno que não é de uma empresa grande.
1. Clique em **Mais informações**.
2. Clique em **Executar assim mesmo**.

![Aviso do Windows](tutorial/03-aviso-windows.png)

## 3. Instale

Clique em **Instalar**. Não precisa escolher pasta nem senha de administrador.

![Instalar](tutorial/02-instalar.png)

No final, deixe marcado **Abrir o Farmador agora** e clique em **Terminar**.

![Terminar](tutorial/02b-concluir.png)

O Farmador vai abrir assim, no canto da tela. Ele também ganha um atalho na **Área de Trabalho** e no **menu Iniciar**. **Deixe ele aberto** e siga pro próximo passo.

![Farmador aberto pela primeira vez](tutorial/04-farmador-aberto.png)

<details>
<summary>Prefere sem instalador? (zip)</summary>

Baixe o `farmador-osircheese-vX.X.X.zip` na [página da versão](https://github.com/oSirCheese/farmador-de-pontos-releases/releases/latest), clique com o botão direito nele → **Extrair Tudo...** → **Extrair**, coloque a pasta num lugar fixo (ex.: Documentos) e abra o **Farmador by oSirCheese.exe**.

![Extrair o zip](tutorial/02-extrair.png)
</details>

## 4. Ligue a segurança da Kick (2FA)

A Kick só deixa fazer o passo 5 se a sua conta tiver **verificação em duas etapas (2FA)**. Isso é aquele código de 6 números que muda a cada 30 segundos no celular. Se você já tem, pule pro passo 5.

**No celular:**

1. Abra a **Play Store** (Android) ou a **App Store** (iPhone).
2. Procure e instale o **Google Authenticator** (é de graça). Serve também o Microsoft Authenticator ou o Authy.
3. Abra o app. Se pedir, entre com sua conta do Google (assim os códigos não se perdem se trocar de celular).

**No PC:**

4. Entre na Kick pelo navegador e abra **[kick.com/settings/security](https://kick.com/settings/security)** (Configurações → **Segurança**).
5. Clique em **Enable 2FA**. Vai aparecer um **QR code** (um quadrado cheio de pontinhos).

**De novo no celular:**

6. No Google Authenticator, toque no **+** e depois em **Ler código QR**.
7. Aponte a câmera para o QR code na tela do PC. Vai aparecer **Kick** na lista, com um código de 6 números.

**De novo no PC:**

8. Digite esses **6 números** no site da Kick e clique em **Continue Setup** (ou continuar/confirmar).

Pronto, a 2FA está ligada.

⚠️ **Importante:**
- O código muda a cada 30 segundos. Se der "código inválido", espere aparecer um novo e digite rápido.
- Se a Kick mostrar **códigos de recuperação**, tire print ou anote num lugar seguro. Eles servem pra entrar se você perder o celular.
- **Não apague** o app autenticador nem a "Kick" de dentro dele: a Kick vai pedir esse código quando você entrar na conta em outro lugar.

![Ligar 2FA na Kick](tutorial/05-kick-2fa.png)

## 5. Crie o "app" na Kick

Calma, não precisa saber programar. É só preencher um formulário. Ele serve pra Kick deixar o Farmador digitar no chat **pela sua conta**.

1. Abra **[kick.com/settings/developer](https://kick.com/settings/developer)** (aba **Developer**).
2. Clique em **Create new**.

![Aba Developer](tutorial/06-kick-developer.png)

Preencha assim:

| Campo | O que colocar |
|---|---|
| **Name** (nome) | Qualquer um. Ex.: `Farmador do seunome` |
| **Description** (descrição) | Qualquer coisa. Ex.: `Meu Farmador` |
| **Redirect URL** | `http://localhost:53682/callback` ← **copie e cole exatamente isso** |
| **Scopes** (permissões) | Marque estas 3: **user:read**, **channel:read** e **chat:write** |

Se tiver mais alguma opção (webhook, etc.), deixe como está. Depois clique em **Create App**.

![Formulário do app](tutorial/07-kick-criar-app.png)

## 6. Copie o Client ID e o Client Secret

Depois de criar, a Kick mostra dois códigos: o **Client ID** e o **Client Secret**. Você vai copiar os dois para o Farmador (passo 7).

🔒 O **Client Secret** é como uma senha: **não mande pra ninguém** nem poste em lugar nenhum.

![Client ID e Client Secret](tutorial/08-kick-client-id.png)

## 7. Conecte o Farmador à sua conta

Volte pro Farmador, na parte **CONTA DA KICK**:

1. Cole o **Client ID** no primeiro campo.
2. Cole o **Client Secret** no segundo campo.
3. Clique em **Autorizar**.

![Colar no Farmador](tutorial/09-farmador-colar.png)

O navegador vai abrir uma página da Kick. Clique em **Permitir** (pode estar escrito *Allow* ou *Authorize*).

![Permitir na Kick](tutorial/10-permitir.png)

Quando aparecer **"Login feito!"**, deu certo. Pode fechar essa aba.

![Login feito](tutorial/11-login-feito.png)

No Farmador, em CONTA DA KICK, agora aparece o **seu nome** em amarelo em vez de "não autorizada".

## 8. Adicione os canais dos amigos

Na parte **CANAIS DOS AMIGOS**:

O canal **lirivini** já vem na lista, marcado. Se não quiser, é só desmarcar a caixinha (ou tirar no **✕**).

Para adicionar outros amigos:

1. Escreva o **nome do canal** do amigo (ou cole o link, tipo `kick.com/fulano`).
2. Clique em **Adicionar**.

Repita para cada amigo. A caixinha amarela ✓ marca quem recebe as frases. Se desmarcar, o canal continua na lista mas não recebe nada. O **✕** tira o canal da lista.

![Adicionar amigos](tutorial/12-farmador-amigos.png)

## 9. Escreva as frases

⚠️ **Sem nenhuma frase o Farmador não digita nada.** Não pule este passo!

1. Clique no título **FRASES** pra abrir.
2. Escreva uma frase (ex.: `salve!`).
3. Clique em **Adicionar**. Coloque quantas quiser.
4. Em **Intervalo**, escolha de quantos em quantos minutos ele digita (o padrão é 30, e o **mínimo é 15**).

**Sorteadas** = ele escolhe uma frase aleatória. **Em sequência** = ele manda na ordem da lista.

![Frases](tutorial/13-farmador-frases.png)

## 10. Pronto! 🎉

Confira se o **Automático** está **ligado (amarelo)**. A partir de agora:

- Quando um amigo abre a live, o Farmador manda uma frase **na hora**, e depois uma a cada intervalo.
- Ele abre sozinho quando você liga o PC (opção **Iniciar com o Windows**).
- Ele se atualiza sozinho quando sai versão nova.

![Farmador funcionando](tutorial/14-farmador-pronto.png)

Pra deixar ele pequeno no canto da tela, clique na setinha **▼** lá em cima. Pra abrir de novo, clique na **▲**.

![Farmador recolhido](tutorial/15-farmador-recolhido.png)

---

## Deu problema?

**"A autorização não deu certo"**
Quase sempre é a **Redirect URL** errada. Volte na Kick (passo 5), clique no seu app e confira se está **exatamente** `http://localhost:53682/callback`, sem espaço e sem barra no final. Confira também se copiou o Client ID e o Client Secret inteiros.

**Não consigo criar o app na Kick**
Falta ligar a 2FA (passo 4).

**O Farmador não digita nada**
Confira: o **Automático** está ligado? Tem pelo menos **uma frase marcada** (passo 9)? O amigo está **ao vivo**? A caixinha do amigo está **marcada**?

**Fechei o Farmador**
É só clicar no atalho **Farmador** da Área de Trabalho ou do menu Iniciar (ou reiniciar o PC, que ele abre sozinho).

**Quero desinstalar**
Configurações do Windows → **Aplicativos** → procure **Farmador** → **Desinstalar**.

**Apareceu "Nova versão... clique para atualizar"**
Clique nessa mensagem. Ele se atualiza e abre de novo sozinho.

---

Desenvolvido por oSirCheese.
