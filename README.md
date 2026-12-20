# LeTech Play — protótipo inicial

Este pacote contém um protótipo web instalável (PWA) para validar a interface e os atalhos do LeTech Play em Android e iPhone.

## O que funciona
- Interface responsiva com identidade LeTech Play.
- Atalho de pesquisa do YouTube que abre o serviço oficial.
- Navegador/atalho de pesquisa que abre sites no navegador do dispositivo.
- Atalhos para serviços de áudio e favoritos.
- Cache básico da interface para abrir a tela inicial offline depois da primeira visita.

## Como testar
1. Publique a pasta `letech-play` em uma hospedagem HTTPS (por exemplo, seu domínio).
2. Android: abra o endereço no Chrome e use **Instalar app** ou **Adicionar à tela inicial**.
3. iPhone: abra no Safari, toque em Compartilhar e escolha **Adicionar à Tela de Início**.

## Próxima etapa para apps nativos
Este protótipo ainda não é um APK nem um aplicativo iOS compilado. Para gerar versões nativas, será necessário criar os projetos Android/iOS (por exemplo, com Capacitor), configurar assinatura, ícones, permissões, testes e distribuição.

## Limite do CarPlay
A Apple não permite que um app comum mostre livremente vídeos do YouTube ou páginas web no CarPlay. Integrações CarPlay dependem de categorias e entitlements aprovados pela Apple. O app não deve reproduzir vídeo enquanto o veículo estiver em movimento. Para CarPlay, a evolução deve focar em recursos de áudio e funções explicitamente autorizadas.
