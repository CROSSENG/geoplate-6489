# Contribuição (Reference Architecture / As-Is)

O GeoPlate 6489 é mantido como arquitetura de referência aberta em regime MIT As-Is.

- Abra Issues apenas para **bugs numéricos reproduzíveis** com entrada, saída esperada e referência normativa/bibliográfica.
- Antes de abrir Pull Request, garanta que `node harness/run_gate.mjs` passe em 100% dos estágios e que nenhum hash em `harness/FROZEN_SHA256.manifest` seja violado sem justificativa técnica formal.
