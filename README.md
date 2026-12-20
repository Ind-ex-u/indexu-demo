# Indexu

[Português brasileiro](README.pt-BR.md)

A private note about a book and a conversation about that book serve different purposes. Indexu is being built to give each a place, while letting people revisit what mattered to them over time. This repository documents the platform and its development.

## The dimensions

| Space | What you can explore |
| --- | --- |
| HOME | The starting point for moving between spaces. |
| IND · Inner Dimension | Personal experiences, private records and reflection. IA Irmã can offer questions when invited. The author decides what resonates. |
| EXD · External Dimension | Expression and interaction with people, content and communities. |
| UD · Unity Dimension | A view across periods that helps a person revisit their experience and its context. |
| IKC | The collective knowledge base. Eligible contributions from EXD require authorization separate from publishing. Private IND entries stay in their original context. |

![Overview of IND, EXD, UD, optional IA Irmã support and the collective knowledge base](visuals/overview.svg)

## Interface references

Cropped historical design references show three interface details. Each crop excludes account details. The fourth image illustrates the period selector found in development. These images document design choices across versions.

| HOME · navigation bar | IND · private space |
| --- | --- |
| ![Home navigation with dimension shortcuts](visuals/home.png) | ![Private-space label and edit control](visuals/ind.png) |

| EXD · exploration and publication | UD · period selector |
| --- | --- |
| ![EXD control groups for exploration, connections and publishing](visuals/exd.png) | ![Concept illustration with previous and next period controls](visuals/ud.svg) |

## Navigation and a personal journey

From HOME, a person can go straight to any dimension. The spaces below are destinations that can be revisited in any order.

![Four peer destinations, HOME, IND, EXD and UD](visuals/navigation.svg)

Someone might save a note about a book in IND, invite a question from IA Irmã, then leave the note private. If they choose, they can write a separate expression for EXD and discuss it with others. Returning to a period in UD does not require a public post.

![Journey from a private entry through optional reflection and an explicit sharing decision, to human interaction and a view over time](visuals/journey.svg)

## Technology

The React and TypeScript frontend presents each dimension. A Node.js and Express backend handles application requests, sessions and permissions. Prisma handles persistence in PostgreSQL. Queued work separates image, audio and video processing from interactive requests. Semantic services process eligible material within the authorized purpose.

![High-level platform architecture showing interface, application, storage, queues, media, semantic services and access control](visuals/architecture.svg)

## Governance

People choose whether to reflect, participate or share. Consent to semantic processing and eligibility for collective knowledge have distinct scopes. AI assistance is optional. The institutional principle is to support personal interpretation and human connection while leaving the person free to disagree, pause or remain silent. A quiet period carries no judgment about the individual.

## Development evidence

| Status | Evidence and scope |
| --- | --- |
| Implemented | Dimension navigation, dedicated media workers and authorization controls for eligible collective contributions exist in the development code. |
| In validation | Seven synthetic examples exercised semantic processing. One produced a partially accepted result. Another required a second response after a rejection. The exercise covered constructed examples. |
| In development | HOME and UD combine implemented interface elements with demonstration data. The full experience is being developed. |
| Planned | An independent international walkthrough using fictional characters and local data. |

![Development milestones from November and December 2026](visuals/milestones.svg)

## Roadmap and walkthrough

The next design review covers the welcome screen, followed by HOME, four Brazilian fictional characters, the three dimensions and an end-to-end journey review. International adaptation, implementation, testing and release review follow. An access link will be added when the independent walkthrough is published.

## Institution and intellectual property

Indexu maintains this overview of its product. The materials are proprietary. This showcase grants no open-source license to the platform or to these materials. [Indexu institutional website](https://indexu.ai/)
