# gitops

**GitOps** é uma forma de gerenciar infraestrutura e aplicações usando o **Git como fonte única de verdade**.

Na prática, você descreve tudo (infraestrutura + deploys + configuração) em arquivos versionados no Git e usa automação para “sincronizar” o estado real do sistema com o que está no repositório.

---

## 🧠 Ideia central

Em GitOps:

* O **Git = verdade oficial**
* Mudanças no sistema acontecem via **pull request**
* Um sistema automatizado aplica essas mudanças no ambiente (Kubernetes, cloud etc.)

---

## ⚙️ Como funciona na prática

1. Você altera arquivos no Git (ex: YAML de Kubernetes)
2. Abre um Pull Request
3. Após aprovação, faz merge no main
4. Um agente GitOps detecta a mudança
5. Ele aplica automaticamente no cluster/infra

---

## 🔁 Fluxo simplificado

```text
Dev → Git (PR) → Merge → GitOps Controller → Infra (Kubernetes/Cloud)
```

---

## 🚀 Ferramentas comuns

* [Argo CD](https://argo-cd.readthedocs.io?utm_source=chatgpt.com) → muito usado em Kubernetes
* [Flux CD](https://fluxcd.io?utm_source=chatgpt.com) → alternativa leve e popular
* [Terraform](https://www.terraform.io?utm_source=chatgpt.com) → infraestrutura como código (não puro GitOps, mas usado junto)
* [Helm](https://helm.sh?utm_source=chatgpt.com) → pacotes de Kubernetes

---

## 📦 Exemplo simples (Kubernetes)

Você pode ter algo assim no Git:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: api
          image: minha-api:v2
```

Quando você muda `v2 → v3` e faz merge, o sistema GitOps atualiza o cluster automaticamente.

---

## 🧩 Vantagens

* Histórico completo (auditoria via Git)
* Rollback fácil (voltar commit)
* Menos erro humano (menos “ssh em servidor”)
* Deploy automatizado e consistente
* Padronização de ambientes (dev/staging/prod)

---

## ⚠️ Desvantagens

* Curva de aprendizado (principalmente com Kubernetes)
* Precisa disciplina no Git
* Nem tudo é simples de versionar (segredos, estados dinâmicos)
* Dependência forte de automação

---

## 🆚 Comparação rápida

| Modelo tradicional | GitOps              |
| ------------------ | ------------------- |
| Deploy manual      | Deploy automático   |
| SSH em servidores  | Declarativo via Git |
| Config espalhada   | Tudo versionado     |
| Difícil rollback   | Rollback com commit |

---

## 💡 Resumo direto

GitOps é basicamente:

> “Se não está no Git, não existe.”

---

Um exemplo real com **Argo CD + Kubernetes**, ou até como aplicar GitOps em projetos simples (tipo Node.js ou Docker).

