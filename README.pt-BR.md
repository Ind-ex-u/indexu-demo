# Indexu

[English](README.md)

Uma anotação privada sobre um livro e uma conversa sobre esse livro têm finalidades diferentes. A Indexu está sendo construída para dar espaço às duas e permitir que cada pessoa revisite o que teve significado ao longo do tempo. Este repositório documenta a plataforma e seu desenvolvimento.

## As dimensões

| Espaço | O que a pessoa pode explorar |
| --- | --- |
| HOME | Ponto de entrada para navegar entre os espaços. |
| IND · Inner Dimension | Experiências pessoais, registros privados e reflexão. A IA Irmã pode propor perguntas quando convidada. O sentido cabe à própria pessoa. |
| EXD · External Dimension | Expressão e interação com pessoas, conteúdos e comunidades. |
| UD · Unity Dimension | Visão por períodos para revisitar experiências e seus contextos. |
| IKC | Base de conhecimento coletivo. Contribuições elegíveis do EXD exigem autorização distinta da publicação. Registros privados do IND permanecem em seu contexto de origem. |

![Visão do IND, EXD, UD, apoio opcional da IA Irmã e base de conhecimento coletivo](visuals/overview.svg)

## Referências das interfaces

As imagens de HOME, IND e EXD são recortes de referências históricas de design. A imagem do UD é uma ilustração conceitual do seletor de período presente no ambiente de desenvolvimento. A aprovação das telas finais está pendente.

| HOME · barra de navegação | IND · espaço privado |
| --- | --- |
| ![Navegação da HOME com atalhos para as dimensões](visuals/home.png) | ![Indicação de espaço privado e controle de edição](visuals/ind.png) |

| EXD · exploração e publicação | UD · seletor de período |
| --- | --- |
| ![Controles de exploração, conexões e publicação no EXD](visuals/exd.png) | ![Ilustração conceitual com controles de período anterior e seguinte](visuals/ud.svg) |

## Navegação e jornada pessoal

A partir da HOME, a pessoa pode ir diretamente a qualquer dimensão. Os quatro destinos podem ser revisitados em qualquer ordem.

![Quatro destinos com livre escolha entre HOME, IND, EXD e UD](visuals/navigation.svg)

Uma pessoa pode guardar no IND uma anotação sobre um livro, pedir uma pergunta à IA Irmã e manter o registro privado. Se quiser, pode escrever uma expressão separada no EXD para conversar com outras pessoas. Para revisitar o período no UD, ela não precisa publicar.

![Jornada do registro privado à reflexão opcional, escolha explícita sobre compartilhar, interação humana e visão temporal](visuals/journey.svg)

## Tecnologia

O frontend, a interface construída com React e TypeScript, apresenta as dimensões. O backend, a parte executada no servidor, usa Node.js e Express para atender solicitações, verificar sessões e permissões. O Prisma organiza a persistência no PostgreSQL. Filas separam o processamento de imagens, áudio e vídeo dos pedidos interativos. Serviços semânticos interpretam materiais elegíveis dentro da finalidade autorizada.

![Responsabilidades da interface, aplicação, persistência, filas, mídia, serviços semânticos e controle de acesso](visuals/architecture.svg)

## Governança

A pessoa escolhe se quer refletir, participar ou compartilhar. A autorização para análise semântica e a elegibilidade para o conhecimento coletivo têm escopos próprios. O apoio da IA é opcional. O princípio institucional é favorecer a interpretação pessoal e as conexões humanas, preservando a liberdade de discordar, fazer uma pausa ou permanecer em silêncio. Um período sem atividade não determina um juízo sobre a pessoa.

## Evidências de desenvolvimento

| Estado | Evidência e alcance |
| --- | --- |
| Implementado | O código em desenvolvimento contém navegação entre as dimensões, processamento de mídia em segundo plano e controles de autorização para contribuições coletivas elegíveis. |
| Em validação | Sete exemplos sintéticos exercitaram o processamento semântico. Um teve resultado parcialmente aceito. Outro exigiu uma segunda resposta após uma rejeição. O ensaio abrangeu exemplos construídos. |
| Em desenvolvimento | O desenvolvimento das experiências completas de HOME e UD continua. |
| Demonstrativo | HOME e UD incluem dados de exemplo para ilustrar o funcionamento de elementos da interface. |
| Planejado | Indexu Experience, uma apresentação internacional independente com personagens fictícios e dados locais. |

![Marcos de desenvolvimento de novembro e dezembro de 2026](visuals/milestones.svg)

Em 29 de novembro foi registrada a integração dos serviços semânticos. Em 13 de dezembro foi definida a contribuição manual à base coletiva. Em 16 de dezembro foi delimitada a validação sintética e, no dia 17, foi registrado o fluxo semântico no desenvolvimento local.

## Próximas etapas e acesso à visita

A próxima revisão visual cobre a recepção. Seguem-se HOME, quatro personagens brasileiros, as três dimensões e a validação da jornada inteira. Adaptação internacional, implementação, testes e revisão para publicação vêm depois. O link de acesso será incluído quando a apresentação independente for publicada.

## Instituição e propriedade intelectual

A Indexu mantém esta vitrine tecnológica. Os materiais são proprietários. Este repositório não concede licença para reutilizá-los ou redistribuí-los. Para tratar de parcerias ou solicitar autorização de uso de um material específico, utilize o [formulário de contato institucional](https://indexu.ai/pt-br/#contact).
