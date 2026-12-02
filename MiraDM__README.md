# MiraDM 5.0.0 — mensagens privadas

Cliente de mensagens do ecossistema MiraFriends, integrado à API central 5.0.0. As conversas antigas continuam no histórico. Para iniciar uma conversa ou enviar novas mensagens, é necessário que a amizade esteja aceita. A busca permite enviar e aceitar solicitações de amizade.

O MiraDM preserva mensagens de texto, anexos de imagem/GIF/vídeo/áudio, edição e exclusão conforme as permissões existentes, atualização de conversas e chamadas WebRTC diretas. A API verifica a regra de amizade também no servidor.

O painel administrativo é carregado em `MiraDM__admin__index.html`, usa sessão limitada emitida pelo MiraServer e valida permissões em cada rota. Contas oficiais criadas no painel exibem a etiqueta **✦ Conta oficial**.

Tema e contraste seguem o Miraculous associado à conta e a preferência geral de modo claro/escuro. Os símbolos originais não são substituídos por ícones genéricos.

O MiraDM continua dependente da API central e de acesso seguro por HTTPS. Chamada WebRTC usa sinalização no servidor, mas mídia é P2P; conectividade em redes restritivas pode exigir TURN configurado no servidor.
