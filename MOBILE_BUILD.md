# Publicação — MiraFriends Web 5.0.2

- **Android / AppMint ou WebView:** importe o ZIP completo `MiraFriends_Web_5.0.2_INTERFACE_REDESIGN.zip` como projeto web. Mantenha `index.html`, os arquivos CSS/JS e todos os recursos no mesmo nível e preserve os nomes dos assets.
- **Site para computador e celulares:** use o pacote completo ou una `MiraFriends_Web_5.0.2_PARTE_1.zip` e `MiraFriends_Web_5.0.2_PARTE_2.zip` na mesma raiz do repositório.
- **Hospedagem estática:** publique a pasta raiz, deixe Build Command vazio e use `.` como Publish Directory.
- **iPhone:** publique o site em HTTPS. No iPhone, abra o endereço no Safari, toque em Compartilhar e escolha “Adicionar à Tela de Início”. Isso instala uma PWA, não gera IPA.
- **Backend:** não substitua nem recrie o serviço de API. A configuração atual `https://mirafriends-big-update.onrender.com` permanece no `mf-cloud-config.js`.

A publicação no provedor e os testes em aparelhos físicos precisam ser feitos nas respectivas contas/dispositivos.
