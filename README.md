# SIER ROTAS

Aplicativo inteligente de cadastro de clientes e otimização automática de rotas.

## Objetivo

Cadastrar clientes por nome e endereço e manter a sequência de visitas atualizada automaticamente, priorizando o menor deslocamento pelas vias reais.

## Regras principais

- Usar a localização GPS atual do usuário como origem dinâmica.
- Considerar clientes em um raio de 30 km em linha reta da origem atual.
- Cadastro simples: nome do cliente e rua/endereço, sem exigir número da casa nem telefone.
- Tentar localizar o endereço automaticamente no mapa.
- Não exigir link de localização no cadastro inicial.
- Oferecer correção por link compartilhado do Google Maps ou WhatsApp somente quando o endereço não for encontrado ou estiver incorreto.
- Interpretar coordenadas do link e salvar a localização confirmada vinculada ao endereço/local, não apenas ao nome do cliente.
- Recalcular a sequência automaticamente após cada cadastro ou correção de localização.
- Traçar o percurso usando ruas e estradas, considerando distância e tempo de deslocamento, não apenas a ordem dos nomes ou números das ruas.
- Permitir abrir a rota no mapa e navegar até os clientes.

## Exemplo de atualização automática

Cadastros: João — Rua 6; Maria — Rua 2; Jode — Rua 14; Fernandes — Rua 7.

A lista esperada para esse exemplo simples fica:

1. Maria — Rua 2
2. João — Rua 6
3. Fernandes — Rua 7
4. Jode — Rua 14

Na utilização real, a sequência final será calculada pelas localizações geográficas e pelo traçado viário a partir da posição GPS atual; a ordem numérica das ruas serve apenas como ilustração.

## Princípios de desenvolvimento

- Interface mobile-first, simples e rápida.
- Não alterar nem depender dos outros aplicativos da S.I.E.R. CORP.
- Separar cadastro, geocodificação, otimização e visualização do mapa.
- Não apresentar uma rota como otimizada se o serviço de roteamento não retornar um resultado válido.
- Preservar os clientes cadastrados e suas coordenadas confirmadas.

## Etapas previstas

1. Protótipo funcional da interface e cadastro local.
2. Integração de GPS, busca de endereço e correção por link.
3. Integração de roteamento viário e reordenação automática.
4. Persistência em nuvem, se necessária.
5. Empacotamento e testes no Android.

## Estado atual

Repositório inicial. Nenhuma integração de mapas, GPS ou nuvem está configurada ainda.
