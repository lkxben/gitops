# Infrastructure deployment

Infrastructure is deployed in two ways:

- **Main path: Argo CD with Kustomize.** Infrastructure manifests are managed from this repository and reconciled by Argo CD. The root `kustomization.yaml` composes the `argocd`, `gateway`, and `vault` resources. Use the Argo CD UI to inspect and sync applications.
- **Alternate path: apply an Argo CD Application manifest.** This is mainly used for Helm-based components. Apply the component's `application.yaml` directly, for example:

  ```sh
  kubectl apply -f apps/infrastructure/cilium/application.yaml
  ```

  These components usually have a sibling `values.yaml` for their Helm configuration; the Application manifest references it. Applying `application.yaml` creates the Argo CD Application—Argo CD then deploys and reconciles the chart. Examples include `cilium`, `kube-prometheus-stack`, `otel-agent`, `otel-gateway`, and `tempo`.
