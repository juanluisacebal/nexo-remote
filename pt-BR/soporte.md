---
lang: pt-BR
doc: soporte
title: "Suporte do Nexo Remote"
description: "O Nexo Remote conecta o seu Mac a servidores remotos e os mostra no Finder."
---

# Suporte do Nexo Remote

O Nexo Remote conecta o seu Mac a servidores remotos e os mostra no Finder.

## Contato

Escreva para **soporte@juanluisacebal.com**. Informe a versão do macOS, a versão do Nexo Remote, o tipo de conexão (SFTP, WebDAV, S3…) e a mensagem de erro, se houver. **Nunca envie senhas nem chaves.**

## Primeiros passos

1. Abra o Nexo Remote e clique em **+** para criar uma conexão.
2. Escolha o tipo e digite o servidor, o nome de usuário e a senha (ou importe a sua chave SSH).
3. Clique em **Testar Conexão**.
4. Salve a conexão e clique em **Adicionar ao Finder**. Ela aparecerá na barra lateral do Finder, em **Localizações**. Se o Finder mostrar o botão **Ativar** na primeira vez, clique nele.

## Perguntas frequentes

### A conexão não aparece no Finder.

Abra **Ajustes do Sistema → Geral → Itens de Início de Sessão e Extensões** e verifique se a extensão do Nexo Remote está ativada.

### O macOS pede permissão para acessar a rede local.

Permita se o servidor estiver na sua rede (um NAS ou outro computador). Você pode mudar isso em **Ajustes do Sistema → Privacidade e Segurança → Rede Local**.

### O Nexo Remote diz que a impressão digital SSH do servidor mudou.

O Nexo Remote memoriza a identidade de cada servidor SSH. Uma mudança pode ser causada por uma reinstalação do servidor ou por um ataque. Se você tiver certeza de que a mudança é legítima, apague a conexão e crie-a novamente.

### Não vejo as alterações feitas no servidor a partir de outro lugar.

O Nexo Remote verifica se há alterações a cada 2 minutos. Para vê-las na hora, clique em **Atualizar** no app.

### Como uma pasta SMB, AFP ou NFS é montada?

O Nexo Remote a entrega ao macOS, que a monta com o seu suporte nativo. Nas pastas SMB, o macOS pede a senha.

### Como abro a área de trabalho remota?

VNC abre com o **Compartilhamento de Tela** do macOS. RDP precisa de um cliente, por exemplo o Windows App da Microsoft. Se um servidor de arquivos tiver uma área de trabalho remota configurada, você verá **Abrir área de trabalho remota** no menu de atalhos do Finder.

### Onde estão as minhas senhas?

Nas Chaves do macOS. O Nexo Remote só as usa para se conectar aos seus servidores. Consulte a [Política de Privacidade](privacidad.html).

## Limitações conhecidas

- FTP com TLS (FTPS) ainda não é compatível. Use SFTP se o seu servidor permitir.
- Amazon S3 e Cloudflare R2: máximo de 5 GB por arquivo.
- O AFP só está disponível até o macOS 26. A Apple o removeu no macOS 27.
- O NFS só está disponível no macOS 26 ou posterior.
