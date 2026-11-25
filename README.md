# tf-module-harbor

Modulo Terraform per gestire risorse su un'istanza [Harbor](https://goharbor.io/) esistente (non la installa). Al momento crea un progetto (`harbor_project`).

## Requisiti

- Terraform
- Provider [`goharbor/harbor`](https://registry.terraform.io/providers/goharbor/harbor) `3.10.8`
- Un'istanza Harbor raggiungibile e un utente con i permessi per creare progetti

## Variabili

| Nome | Tipo | Default | Descrizione |
|---|---|---|---|
| `project_name` | `string` | `""` | Nome del progetto Harbor |
| `public` | `bool` | `false` | Progetto pubblico |
| `vulnerability_scanning` | `bool` | `true` | Scansione automatica delle immagini al push |
| `enable_content_trust` | `bool` | `false` | Blocca il pull di immagini non firmate (notary) |
| `enable_content_trust_cosign` | `bool` | `false` | Blocca il pull di immagini non firmate (cosign) |
| `harbor_url` | `string` | `""` | URL dell'istanza Harbor |
| `harbor_username` | `string` | `""` | Utente per l'autenticazione |
| `harbor_password` | `string` | `""` | Password per l'autenticazione |

## Utilizzo

Non committare mai le credenziali: passa la password come variabile d'ambiente.

```sh
export TF_VAR_harbor_password="..."   # ad esempio da gopass
terraform init
terraform plan \
  -var harbor_url=https://harbor.example.com \
  -var harbor_username=admin \
  -var project_name=my-project
```

## Devcontainer

Il repository include `.devcontainer/devcontainer.json` (compatibile con DevPod e VS Code):

- immagine Debian, stesso UID/GID dell'host, shell bash;
- Terraform, tflint e terraform-docs;
- estensioni `editorconfig` e `hashicorp.terraform`, con formattazione al salvataggio per i file Terraform;
- font FiraCode Nerd Font (da installare sull'host);
- `TF_VAR_harbor_password` viene letta dall'ambiente dell'host;
- l'agent SSH viene inoltrato da DevPod/VS Code (serve una chiave caricata con `ssh-add` sull'host).
