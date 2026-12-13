# k6-app-ping-lab

Cenários k6 da app **`spring-app-ping-lab`** (`GET /ping` → `pong`),
extraídos do `spring-pipeline-lab` para que o workflow de carga do pipeline
seja realmente reutilizável: ele não conhece mais nenhum cenário específico,
apenas executa o script indicado pelo caller (`k6_repo` + `k6_script`).

## Cenários

| caminho                  | o que exercita                                  |
| ------------------------ | ----------------------------------------------- |
| `scenarios/ping-load.js` | arrival-rate de `GET /ping` (30 req/s × 60s)    |

## Rodar manualmente

```sh
k6 run --env BASE_URL=http://galaxy-a50:30081 \
       --env RATE=30 --env DURATION=60s \
       scenarios/ping-load.js
```

Sem k6 instalado (Docker, a partir deste repo):

```sh
docker run --rm --network host -v "$PWD:/work" grafana/k6 run \
  --env BASE_URL=http://galaxy-a50:30081 \
  --env RATE=30 --env DURATION=60s \
  /work/scenarios/ping-load.js
```

## Via CI (relatório de escala)

O relatório completo (k6 + snapshots do HPA/pods no cluster) roda pelo
workflow reutilizável do pipeline, chamado pelo `load-test.yml` do repo da
app — que aponta para este repo:

```yaml
uses: AugustoSavi/spring-pipeline-lab/.github/workflows/load-test.yml@main
with:
  k6_repo: AugustoSavi/k6-app-ping-lab
  k6_script: scenarios/ping-load.js
  # ...
```
