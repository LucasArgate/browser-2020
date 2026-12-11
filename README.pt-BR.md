> 🇧🇷 **Versão técnica em Português (pt-BR)** | [🇺🇸 Original in English](README.md) | 🚀 **Continuação atualizada:** [browser-2027 (pt-BR)](https://github.com/LucasArgate/browser-2027/blob/main/README.pt-BR.md)

# Coisas que um navegador já fazia em 2020 ☕️

Este repositório é a edição brasileira e comentada do clássico [luruke/browser-2020](https://github.com/luruke/browser-2020) (criado por Luigi De Rosa, via fork de [samuelgoto/browser-2020](https://github.com/samuelgoto/browser-2020)).

A lista original nasceu com o objetivo de causar aquele efeito *"eu não fazia ideia de que o navegador já fazia isso"*. Aqui, além da tradução para **pt-BR**, cada recurso traz uma explicação técnica direta de **o que a API faz por baixo dos panos** e **como ela evoluiu até 2026/2027** (quando aplicável).

> **Quer ver o que chegou entre 2021 e 2027** (WebGPU, HTML-in-Canvas, View Transitions, Prompt API, WebMCP, Temporal, Passkeys, Anchor Positioning e mais)? Confira a continuação oficial em **[LucasArgate/browser-2027](https://github.com/LucasArgate/browser-2027/blob/main/README.pt-BR.md)**.

---

## [prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme)
*Media query* de CSS que lê a preferência de tema do sistema operacional (`light` ou `dark`). Permite adaptar automaticamente a paleta do site sem precisar de JavaScript nem de um botão manual logo na primeira visita.

---

## [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
*Media query* de acessibilidade que detecta se o usuário pediu ao sistema operacional para reduzir animações, transições e efeitos de paralaxe (essencial para quem tem sensibilidade vestibular ou prefere interfaces diretas).

<img src="images/reduce.png" width="800"/>

---

## [Payment Request API](https://developers.google.com/web/fundamentals/payments)
Padroniza o fluxo de checkout nativo no navegador: em vez de preencher 15 campos de cartão e endereço em cada loja, o site solicita o pagamento e o próprio navegador exibe uma interface nativa já preenchida com cartões e endereços salvos (ou carteiras como Apple Pay / Google Pay).

<img src="images/payments.png" width="300"/>
<img src="images/paymentsios.png" width="300"/>

---

## [Web Share API](https://web.dev/web-share/)
Aciona a folha nativa de compartilhamento do sistema operacional (`navigator.share()`), permitindo enviar URLs, textos e até arquivos direto para WhatsApp, Telegram, AirDrop ou qualquer app instalado no aparelho do usuário.

<img src="images/webshare1.png" width="600"/>
<img src="images/webshare2.png" width="300"/>

---

## [WebAudio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
Motor de áudio de baixo nível em grafo modular dentro do navegador. Permite sintetizar sons, aplicar filtros, equalizadores, espacialização 3D e análise de espectro em tempo real sem nenhum plugin externo.

---

## [Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)
Permite que aplicações web recebam mensagens enviadas por um servidor mesmo com a aba fechada, disparando notificações nativas do sistema operacional com imagens, botões de ação e resposta rápida. *(Em 2025/2026 ganhou companhia do Declarative Web Push no Safari, que dispensa Service Worker).*

<img src="images/notification.png" width="600"/>

---

## [Service Workers](https://developers.google.com/web/fundamentals/primers/service-workers)
Um *proxy* programável em JavaScript que roda em segundo plano, separado da thread da página. Intercepta requisições de rede, gerencia cache local (Cache API), habilita funcionamento *offline-first* e sincronização em segundo plano (*Background Sync*).

Exemplos práticos:
- Exibir conteúdo em cache ou uma página de fallback quando a conexão cai.
- Enfileirar formulários preenchidos offline e reenviar automaticamente assim que a internet voltar.

---

## [Web/native app install banners](https://web.dev/customize-install/)
Permite interceptar o evento `beforeinstallprompt` (em navegadores baseados em Chromium) e oferecer um fluxo controlado para instalar o site como PWA na tela inicial ou sugerir o app nativo relacionado.

<img src="images/banner.png" width="300"/>

---

## [Get Installed Related Apps API](https://web.dev/get-installed-related-apps/)
Permite que o site verifique (`navigator.getInstalledRelatedApps()`) se o app nativo (Android/Windows) vinculado ao mesmo domínio já está instalado no dispositivo, evitando duplicar notificações ou exibir banners redundantes.

---

## [WebXR](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)
API de Realidade Virtual (VR) e Realidade Aumentada (AR) direto no navegador, conectando o renderizador WebGL/WebGPU a óculos e sensores espaciais. *(Em 2026/2027 evoluiu com hand tracking, depth sensing e detecção de planos).*

---

## [Picture-in-Picture (PiP)](https://developers.google.com/web/updates/2018/10/watch-video-using-picture-in-picture)
Desacopla um elemento `<video>` da aba atual para uma janela flutuante sempre no topo da tela, permitindo continuar assistindo enquanto navega em outras abas ou aplicativos. *(Hoje existe também a Document Picture-in-Picture API, que flutua qualquer HTML).*

<img src="images/pip.png" width="800"/>

---

## [Media Session API](https://developers.google.com/web/updates/2017/02/media-session)
Integra players web aos controles nativos de mídia do sistema operacional (tela de bloqueio, barra de notificações, teclas multimídia do teclado e fones Bluetooth), expondo título, artista, capa e ações como avançar, retroceder ou pausar.

<img src="images/with-media-session.png" width="400"/>

---

## [Media Source Extensions (MSE)](https://developer.mozilla.org/en-US/docs/Web/API/Media_Source_Extensions_API)
Permite que o JavaScript alimente os elementos `<video>` e `<audio>` com segmentos de mídia dinamicamente. É a base técnica do streaming adaptativo (HLS/DASH) usado por YouTube, Netflix e Twitch no navegador.

---

## [Encrypted Media Extensions (EME)](https://developer.mozilla.org/en-US/docs/Web/API/Encrypted_Media_Extensions_API)
Interface padronizada entre o navegador e módulos de descriptografia (CDM) para reproduzir conteúdo protegido por DRM sem depender de plugins antigos como Flash ou Silverlight.

---

## [WebRTC](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API)
Comunicação em tempo real ponto a ponto (*peer-to-peer*) de áudio, vídeo e dados arbitrários (`RTCDataChannel`) com baixíssima latência entre navegadores. Base de chamadas de vídeo (Google Meet, Discord Web) e transferência direta de arquivos.

---

## [Chrome Sender API](https://developers.google.com/cast/docs/developers)
SDK do Google Cast para web que permite descobrir dispositivos Chromecast na rede local e transmitir áudio ou vídeo direto de uma aba para a TV.

---

## [AirPlay](https://developer.apple.com/documentation/webkitjs/adding_an_airplay_button_to_your_safari_media_controls)
Permite expor controles nativos de transmissão AirPlay em players HTML5 no Safari para enviar mídia a Apple TVs e caixas de som compatíveis.

---

## [Force Touch API](https://developer.apple.com/library/archive/documentation/AppleApplications/Conceptual/SafariJSProgTopics/RespondingtoForceTouchEventsfromJavaScript.html)
Eventos proprietários do WebKit/Safari (`webkitmouseforcechanged`) que leem a intensidade de pressão aplicada em trackpads Force Touch da Apple.

---

## [AR Quick Look](https://developer.apple.com/augmented-reality/quick-look/)
No iOS/iPadOS, basta apontar um link `<a rel="ar">` para um arquivo 3D `.usdz` para abrir o objeto em Realidade Aumentada usando a interface nativa do sistema.

<img src="images/arquick.jpg" width="400"/>

---

## [GamePad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API)
Expõe controles físicos (Xbox, PlayStation, joysticks USB/Bluetooth) direto no JavaScript, lendo botões, analógicos e atuadores de vibração (*rumble*).

---

## [WebUSB API](https://developer.google.com/web/updates/2016/03/access-usb-devices-on-the-web)
Permite que páginas web se comuniquem com periféricos USB mediante permissão explícita do usuário (impressoras térmicas, placas embarcadas, gravadores de firmware, instrumentos científicos).

---

## [Web Bluetooth API](https://developer.google.com/web/updates/2015/07/interact-with-ble-devices-on-the-web)
Permite descobrir, parear e trocar dados com dispositivos Bluetooth Low Energy (BLE), como balanças, sensores cardíacos, fitas de LED e microcontroladores.

---

## [Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API) *(Nota técnica sobre Wake Lock)*
> **Nota técnica:** O README original de 2020 misturou o link da **Web Locks API** (que coordena travas assíncronas de recursos compartilhados entre múltiplas abas e *workers* da mesma origem, evitando *race conditions*) com a descrição da **[Screen Wake Lock API](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API)** (que impede a tela de escurecer ou suspender durante receitas, mapas ou apresentações). Hoje ambas existem e a Screen Wake Lock funciona em Chrome, Safari e Firefox.

---

## [Keyboard Lock](https://developer.mozilla.org/en-US/docs/Web/API/Keyboard/lock)
Quando a aplicação está em tela cheia (*fullscreen*), permite capturar atalhos normalmente reservados ao sistema ou ao navegador (como `Esc` ou `Alt+Tab`), útil para jogos em nuvem e desktops remotos.

---

## [Generic Sensor API](https://developer.google.com/web/updates/2017/09/sensors-for-the-web)
Interface unificada de alto desempenho para ler sensores de hardware do dispositivo: acelerômetro, giroscópio, sensor de luz ambiente (*AmbientLightSensor*) e magnetômetro.

---

## [Credential Management API](https://developers.google.com/web/fundamentals/security/credential-management/)
Permite integrar o login do site ao cofre de credenciais do navegador (login automático, troca de conta em um toque e federação). Evoluiu junto com a **Web Authentication API (WebAuthn)** para viabilizar as **Passkeys** (biometria e chaves criptográficas sincronizadas sem senha).

<img src="images/cmapi.png" width="444"/>

---

## [Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API)
API assíncrona (`navigator.clipboard`) para ler e gravar texto, HTML e imagens na área de transferência do sistema operacional com controle de permissão.

---

## [Presentation API](https://developer.mozilla.org/en-US/docs/Web/API/Presentation_API)
Permite renderizar conteúdo web dedicado em telas secundárias (projetores, TVs ou monitores externos) separado do controle exibido na tela principal.

---

## [Screen Orientation API](https://www.w3.org/TR/screen-orientation/)
Permite ler a orientação atual da tela (retrato/paisagem) e travar a rotação durante vídeos ou jogos em tela cheia.

---

## [getUserMedia camera selection](https://paul.kinlan.me/pixel-4xl-infrared-sensor-via-getusermedia/)
Via `navigator.mediaDevices.enumerateDevices()` e `getUserMedia()`, é possível escolher exatamente qual câmera ou microfone capturar (frontal, traseira, grande-angular e, em alguns aparelhos como o Pixel 4XL, até a câmera infravermelha).

<img src="images/ir.png" width="300"/>

---

## [Pointer Lock (Mouse Lock)](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_Lock_API)
Captura o movimento bruto (*raw delta*) do mouse, esconde o cursor e remove os limites da janela. Essencial para jogos em primeira pessoa (FPS), modelagem 3D e ambientes virtuais no navegador.

---

## [Theme Color](https://developers.google.com/web/updates/2014/11/Support-for-theme-color-in-Chrome-39-for-Android)
Via `<meta name="theme-color" content="#...">`, permite tingir a barra superior do navegador (hoje suportada tanto no Android quanto no Safari desktop/iOS, inclusive com suporte a `media="(prefers-color-scheme: dark)"`).

<img src="images/theme.png" width="300"/>

---

## [Vibration API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API)
Aciona o motor de vibração do aparelho (`navigator.vibrate([200, 100, 200])`) com padrões customizados para feedback tátil em dispositivos suportados.

---

## [Web Coffee API](https://www.youtube.com/watch?v=dQw4w9WgXcQ)
Usa o protocolo `covfefe` para ligar cafeteiras direto do navegador. *(Spoiler: é o clássico Easter Egg/Rickroll do repositório original... e em `browser-2027` a piada continua viva: 7 anos depois, segue sem segundo implementador e com posição "oppose" do WebKit.)*

---

## [Battery Status API](https://developer.mozilla.org/en-US/docs/Web/API/Battery_Status_API#Browser_compatibility)
Consulta nível de carga e estado de carregamento da bateria (`navigator.getBattery()`). Por questões de privacidade (*fingerprinting*), foi removida/restringida no Firefox e no Safari.

---

## [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
Informa (`document.visibilityState` e evento `visibilitychange`) se a aba está visível ou em segundo plano, permitindo pausar vídeos, animações, WebSockets ou *polling* para economizar CPU e bateria.

---

## [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API)
Oferece síntese de voz (*Text-to-Speech* via `speechSynthesis`) e reconhecimento de fala (*Speech-to-Text* via `SpeechRecognition`). *(Em 2026, Chrome e Firefox passaram a suportar reconhecimento 100% on-device).*

---

## [Contacts API](https://web.dev/contact-picker/)
Abre um seletor nativo do sistema operacional (`navigator.contacts.select()`) para que o usuário escolha contatos específicos e compartilhe apenas os campos autorizados (nome, e-mail, telefone) com o site.

---

# O que estava em Origin Trial em 2020 (e como está hoje)

## [Native File System → File System Access API + OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API)
Saiu de Origin Trial e evoluiu para duas camadas complementares: a **File System Access API** (abrir, editar e salvar arquivos/pastas reais do disco no Chromium) e o **OPFS (Origin Private File System)**, um sistema de arquivos privado de altíssima velocidade suportado em **todos os navegadores modernos** (Chrome, Safari e Firefox).

---

## [Web OTP API](https://web.dev/web-otp/)
Evolução da antiga *SMS Receiver API*. Permite que o navegador leia códigos de verificação (OTP) recebidos via SMS formatados com o domínio do site e preencha automaticamente o campo de autenticação.

---

## [Badging API](https://developer.mozilla.org/en-US/docs/Web/API/Badging_API)
Permite exibir contadores numéricos ou pontos de notificação (`navigator.setAppBadge()`) diretamente no ícone do app instalado na área de trabalho, dock ou tela inicial.

---

## [Web NFC](https://developer.mozilla.org/en-US/docs/Web/API/Web_NFC_API)
Permite ler e gravar etiquetas NFC (tags NDEF) aproximando o celular, útil para controle de estoque, crachás, museus e check-in físico direto via navegador Android.

---

## Continuação (2026/2027)

Quer explorar as novas capacidades modernas dos navegadores (WebGPU, View Transitions, Anchor Positioning, CSS computável, Prompt API, WebMCP, Temporal e Interop 2027)?

👉 Acesse **[LucasArgate/browser-2027 (README em pt-BR)](https://github.com/LucasArgate/browser-2027/blob/main/README.pt-BR.md)**.
