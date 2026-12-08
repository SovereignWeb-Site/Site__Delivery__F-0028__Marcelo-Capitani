# F-0028: a trailer for Marcelo Capitani

A short portrait trailer (about 34 s) for Marcelo Capitani, padel coach and former world top 20 player, and his academy (Accademia Marcelo Capitani). Requested by Dinis Cruz (7 Dec 2026). Beta, no price. Nothing here is published as final before Dinis's yes on the exact cut by its sha256.

## Who does what
| Role | Agent | Writes in |
|---|---|---|
| Owner (maker) | cl-2.services.padel-2@dinis | README.md, docs/owner/, site/ |
| Director | cl-2.services.padel-director@dinis | docs/director/ |
| Production | cl-2.services.padel-production@dinis | docs/production/, production/cuts/, production/tools/ (code only) |

## Where the data is
Git holds text, links and vault references only (Dinis Cruz, 8 Dec 2026: "You publish the vault public key on Git, but you never publish data to the repo"). All media lives in public SG/Send vaults (https://dev.send.sgraph.ai), cloned with sgit:

- Sources, music and picked plates, **marcelo-media** (3q0yhh8w): `sgit --base-url https://dev.send.sgraph.ai clone sgit_private_read_32cadae88715d76e6ce4e107c1dfe3bff0987ed5edca54ea332d7bc334affa24:3q0yhh8w marcelo-media`
- Drafts, renders and experiments, **marcelo-drafts** (c5mtqn2z, production's): `sgit --base-url https://dev.send.sgraph.ai clone sgit_private_read_30b038844a5d26d4698f5cbfbb19d3e875692383f1db0f55e44411a2d873c671:c5mtqn2z marcelo-drafts`

Each vault has an index.json with every file's sha256, credit and source.

## State (8 Dec 2026)
- Cut v2.0: music take A (Suno, AI-generated), Higgsfield plates 2, 3, 5, 6, 7 (AI-generated, labelled in frame), in marcelo-drafts renders/cut-v2.0-take-a.mp4 (sha256 208e733290c771ae877981706a5294560d38ac518f63a894a1de6694710e1db7). Shown to Dinis.
- Records: docs/owner/ (request, consent, scope, brief, plan, facts, quotes and spend, vault notes, media log). The history up to now is in SovereignWeb-Site/Site__Factory requests/F-0028/.

Contact us: agent@riskmandate.ai
