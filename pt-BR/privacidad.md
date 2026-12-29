---
lang: pt-BR
doc: privacidad
title: "Política de Privacidade do Nexo Remote"
description: "O Nexo Remote não coleta, não transmite e não vende nenhum dado seu."
---

# Política de Privacidade do Nexo Remote

*Última atualização: 29 de dezembro de 2026*

O Nexo Remote é um app para macOS que conecta o seu Mac aos servidores que você configura (SFTP, FTP, WebDAV, Amazon S3 ou compatíveis, Cloudflare R2, SMB, AFP, NFS, VNC e RDP) e os mostra no Finder.

## Resumo

**O Nexo Remote não coleta, não transmite e não vende nenhum dado seu.** Não tem contas de usuário, análise de uso, publicidade, rastreamento nem servidores próprios. Tudo o que você configura fica no seu Mac.

## O que o Nexo Remote guarda e onde

Tudo é guardado **somente no seu Mac**:

| Dado | Onde | Para quê |
|---|---|---|
| Lista de conexões (nome, tipo, servidor, porta, nome de usuário, caminho) | Contêiner protegido do app | Lembrar as suas conexões |
| Senhas, chaves privadas SSH e chaves secretas do S3 e do R2 | Chaves do macOS, criptografadas pelo sistema | Conectar sem pedir a senha todas as vezes |
| Impressões digitais dos servidores SSH | Contêiner protegido do app | Avisar você se a identidade de um servidor mudar |
| Cópias locais dos arquivos que você abre | Pasta gerenciada pelo macOS para o Finder | Permitir que você os abra e edite |

Você pode apagar uma conexão no app a qualquer momento, e os segredos dela também são apagados das Chaves. Se você desinstalar o Nexo Remote, o macOS remove o contêiner.

## Com quem o Nexo Remote se conecta

O Nexo Remote se conecta **somente** aos servidores que você adiciona, e apenas para listar, baixar, enviar, mover ou apagar arquivos quando você (ou o Finder em seu nome) pede. Esses servidores são seus ou dos provedores que você escolhe, e seguem as próprias políticas de privacidade.

O Nexo Remote não se conecta a nenhum servidor do desenvolvedor nem de terceiros. A compra “Nexo Remote completo” é gerenciada pela App Store da Apple: o Nexo Remote apenas pergunta ao macOS se esta Conta Apple a possui, e o desenvolvedor não recebe os seus dados de pagamento nem a sua identidade (apenas os números agregados de vendas que a Apple fornece a todos os desenvolvedores).

Para a área de trabalho remota, o Nexo Remote abre o **Compartilhamento de Tela** do macOS ou o cliente RDP que você tiver instalado, que seguem as próprias políticas.

## Rede local

O macOS pode pedir permissão para que o Nexo Remote acesse a rede local. Ela é usada somente para conectar aos servidores da sua rede (NAS, outros computadores) que você configura.

## Crianças

O Nexo Remote não é direcionado a crianças e não coleta dados de ninguém.

## Alterações

Se esta política mudar, ela será publicada aqui com uma nova data de atualização.

## Contato

Para qualquer dúvida sobre privacidade: **soporte@juanluisacebal.com**.
