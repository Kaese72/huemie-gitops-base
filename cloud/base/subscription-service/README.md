# subscription-service secrets

Same reasoning as `cloud-user-registry` (see `../cloud-user-registry/README.md`):
this runs on shared cloud infrastructure, so its credentials are generated
and applied out of band instead of bootstrapped in-cluster.

`subscription-service.yaml` expects the following to already exist in the
`huemie-cloud` namespace before this kustomization is synced.

## `subscription-service-secret`

A generic `Secret` with one key:

| Key | Used for |
|---|---|
| `database.password` | the `subscription-service` MariaDB user's password (read by the `User` CR's `passwordSecretKeyRef` and by the api, daily job and migrater as `DATABASE_PASSWORD`) |

Generate and apply it once, before syncing this kustomization (the pods
reference it without a default and will not start otherwise):

```sh
DB_PASSWORD=$(head -c 32 /dev/urandom | base64 | tr -d '\n')

kubectl create secret generic subscription-service-secret -n huemie-cloud \
  --from-literal="database.password=$DB_PASSWORD"
```

## Calls between services

These need no secret. Services authenticate as their own Kubernetes
ServiceAccount, with a projected, audience-bound token:

* subscription-service calls cloud-user-registry's internal listener with the
  audience `humi-cloud-user-registry-internal` (see
  `../cloud-user-registry/README.md`).
* Services that call Consume or Release (port 8081, never routed by the
  ingress) use the audience `humi-subscription-service-internal`. Nothing calls
  them yet. A new caller needs its own ServiceAccount, added to
  `internalTrustedServiceAccountNames` in subscriptions' `main.go`, and a rule
  in the NetworkPolicies of both services.

## `cloud-user-registry-rsa-verify-key`

Not created here: this reuses the Secret documented in
`../cloud-user-registry/README.md`. subscription-service verifies the same use
tokens cloud-user-registry issues.

## Rotation

The `Secret` is read on pod start only. Rotating means updating it and
restarting the `subscription-service` Deployment (the daily job picks it up on
its next run). The ServiceAccount tokens are rotated by Kubernetes.

## Daily job

`subscription-service-daily-job` runs at 00:15 UTC. To run it by hand:

```sh
kubectl create job --from=cronjob/subscription-service-daily-job subscription-service-daily-job-manual -n huemie-cloud
```
