# Guia Definitivo: Como configurar o Cedilha (ç) no Linux (Wayland/KDE)

Depois de um bom tempo batendo cabeça e procurando alternativas para solucionar meu problema com o `ç`, eu posso dizer que finalmente encontrei uma solução (créditos ao meu mano Gemini pelo auxílio e paciência durante todo o processo). Então vamos lá para o guia:

Se você usa um teclado **US International** (padrão americano) no Linux, especialmente em distros baseadas em Arch (como o CachyOS) usando a interface **KDE Plasma no Wayland**, sabe o quanto isso pode ser frustrante. O comportamento padrão do `´ + c` costuma cuspir um `ć`, e as aspas exigem que você aperte a barra de espaço toda vez (o que é horrível para programar).

Abaixo está o passo a passo de como resolvi isso em todas as camadas do sistema (VS Code, Navegadores e Apps nativos).

---

## Passo 1: Configurando a Base do Sistema (Root)

O primeiro passo é garantir que a "raiz" do sistema operacional entenda qual é o seu teclado. Isso evita que o "layout fantasma" genérico volte a assombrar o seu PC após atualizar a tela ou reiniciar.

Abra o seu terminal e execute o comando abaixo:
```
sudo localectl set-x11-keymap us pc104 intl
```


*Isso trava o layout base como **US International** com a variante **intl** (teclas mortas).*

---

## Passo 2: Instalando e Ativando o Fcitx 5

Aplicativos baseados em Electron/Chromium (como VS Code, Chrome, Brave e Discord) costumam ignorar as regras nativas do Wayland. O **Fcitx 5** é o motor de idioma que vai obrigar esses apps a respeitarem o seu teclado.

**1. Instale os pacotes no terminal:**

```
sudo pacman -S fcitx5-im
```

*(Quando perguntar quais pacotes instalar, dê Enter para instalar todos: fcitx5, configtool, gtk e qt).*

**2. Ative o motor no KDE Plasma:** Vá em **Configurações do Sistema** -> **Teclado** -> **Teclado Virtual**. 

<img width="661" height="355" alt="image" src="https://github.com/user-attachments/assets/c967f8d9-eb53-41ff-a58c-39a9ae859ca6" />


- Selecione a opção `Fcitx 5` e clique em **Aplicar**.

<img width="930" height="687" alt="image" src="https://github.com/user-attachments/assets/37a59c77-87b1-46dc-8a44-e2b1dafc37e2" />


*Estou usando a versão `Fcitx 5 Wayland Launcher (Experimental)` no meu PC mas recomendo que use a `Fcitx 5` para não ter problemas.*
*(Vamos prosseguir)*

---

**3. Configure o Fcitx 5 para o seu idioma:** Abra o aplicativo de configuração do Fcitx 5 buscando por `Fcitx` e apertando nessa opção de **Input Method**

<img width="659" height="416" alt="image" src="https://github.com/user-attachments/assets/ada9ca58-ffe0-45c3-a6c4-8b27ee591c66" />

Obs: se você não conseguir pode digitar o comando abaixo no terminal (certifique-se de fechar todas as janelas referentes ao **Fcitx** pois pode não abrir)
```
fcitx5-configtool
```

* Na parte de  (*Input Method Off* ), deixe **APENAS** a opção: `Keyboard - Inglês (EUA) - Inglês (EUA, intern., com teclas mortas)`. Remova qualquer outra.

<img width="927" height="679" alt="image" src="https://github.com/user-attachments/assets/0d51af65-b61f-4e1a-8ead-06ab3aa13927" />

* Embaixo dessa lista, clique em **Select system layout...**

<img width="927" height="679" alt="image" src="https://github.com/user-attachments/assets/caa7c245-9afa-454b-8c6d-1400e2876cf1" />

*  E garanta que a variante também está como `Inglês (EUA, intern., com teclas mortas)`.

<img width="927" height="679" alt="image" src="https://github.com/user-attachments/assets/836f1c4d-0784-4af3-bc9d-fd2fb6ab12e5" />


* Clique em Aplicar.

---

## Passo 3: Limpando Variáveis de Ambiente (A Ponte para o Wayland)

Se você já tentou tutoriais antigos (que mandam colocar `GTK_IM_MODULE=xim`), isso vai causar erros no Wayland moderno. Vamos fazer do jeito certo.

Crie ou edite o arquivo de variáveis do seu usuário:

```
mkdir -p ~/.config/environment.d
```
```
nano ~/.config/environment.d/teclado.conf
```

Deixe o arquivo **exatamente** assim (as duas primeiras vazias para evitar conflitos com o KWin, e a última apontando para o Fcitx):

```
GTK_IM_MODULE=
QT_IM_MODULE=
XMODIFIERS="@im=fcitx"
```

<img width="919" height="495" alt="image" src="https://github.com/user-attachments/assets/0d4e447f-9b25-4c5a-8779-a81901783fa8" />



*Salve e saia do editor `Ctrl + O` (Vai pedir para salvar) `Enter` (Salva) `Ctrl + X` (Fecha).*

---

## Passo 4: O Dicionário de Teclas (.XCompose)

Aqui é onde a mágica acontece. Vamos criar o mapa que diz ao sistema como fazer o cedilha e vamos adicionar um **truque de ouro para devs**: fazer a aspa reta (`'`) e a aspa dupla (`"`) saírem rápido com um toque duplo, sem precisar apertar o espaço!

Crie o arquivo na sua pasta Home:

``` 
nano ~/.XCompose
```

Cole este código:

```
include "%L"

# Regras do Cedilha
<dead_acute> <c> : "ç" ccedilla
<dead_acute> <C> : "Ç" Ccedilla

# Regras para sair aspa reta com a barra de espaço
<dead_acute> <space> : "'" apostrophe
<dead_diaeresis> <space> : "\"" quotedbl

# TRUQUE TURBO: Apertar a tecla duas vezes seguidas solta a aspa direto (sem espaço)
<dead_acute> <dead_acute> : "'" apostrophe
<dead_diaeresis> <dead_diaeresis> : "\"" quotedbl


```

Deve ficar assim:

<img width="919" height="495" alt="image" src="https://github.com/user-attachments/assets/ee7ae7a9-3b8e-44f0-a2a6-03b8ae09f443" />


*(Salve e saia do editor apertando `Ctrl + O`  `Enter`  `Ctrl + X`).*

---

## Passo 5: Travando o Menu do KDE (O Toque Final)

Para o KDE não ficar brigando com o Fcitx 5 pelo controle do teclado, precisamos alinhar a interface visual.

1. Vá novamente em **Configurações do Sistema** -> **Teclado** -> Aba **Teclado**.
2. Certifique-se de que a opção de Layouts está com o botão **Habilitar** ativado.
3. Clique em **Adicionar...** e coloque o **Inglês (EUA)** com a variante **Inglês (EUA, intern., com teclas mortas)**.
4. Apague qualquer outro layout genérico que estiver na lista (deixe apenas este).
5. Clique em **Aplicar**.

<img width="934" height="686" alt="image" src="https://github.com/user-attachments/assets/b5e4769b-35e1-4795-a157-28210e69f52e" />

---

### Finalizando!

Faça um **Logoff** ou reinicie a máquina.

Quando você voltar, o seu ambiente estará 100% liso. Teste no VS Code, no navegador ou no bloco de notas do sistema. O seu `' + c` vai sair um belo `ç` e as suas aspas estarão fluidas para codar sem travamentos.

Espero que esse guia salve o dia de mais gente que, assim como eu, estava quase desistindo de programar no Linux por causa de um teclado americano! Se tiverem dúvidas ou funcionou para vocês, deixem aí nos comentários.

