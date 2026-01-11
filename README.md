# Bazel deploy_env + rules_cc crash repro (Fedora 43)

This repository reproduces a crash in **Bazel built from source** on
**Fedora 43 (GCC 15.2.1)** when using `java_binary(deploy_env=...)`.

The same project builds successfully with the **official Bazel 8.5.0
release binary**, but fails when using a locally built `bazel-dev`.

The failure occurs during Starlark builtin initialization in `rules_cc`
(`_cc_internal.freeze` missing).

---

## Environment

Reproduced on:

- OS: Fedora 43
- GCC: 15.2.1
- Java: OpenJDK 25
- Bazel (working): official **Bazel 8.5.0**
- Bazel (broken): locally built from source (`bazel-dev`)
- Bzlmod: enabled

---

## How to reproduce

### 1. Clone this repository

```bash
git clone rules_java_issue_342
cd rules_java_issue_342
bazel-dev build framework
```

