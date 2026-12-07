<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Melih Zıngıl — Software Engineer · Distributed Systems · Full-stack" />
</p>

<p align="center">
  <b>I build software that has to keep running.</b><br/>
  Distributed systems, micro-frontends, and the tooling that keeps them honest.
</p>

---

## 🛰️ What I work on

<p align="center">
  <img src="assets/focus.svg" width="100%" alt="Frontend architecture · Services &amp; events · Platform &amp; delivery · AI-assisted engineering" />
</p>

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=angular,ts,java,spring,kafka,postgres,redis,py&perline=8" alt="Angular, TypeScript, Java, Spring, Kafka, PostgreSQL, Redis, Python" /><br/>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,jenkins,elasticsearch,prometheus,grafana,git,linux&perline=8" alt="Docker, Kubernetes, Jenkins, Elasticsearch, Prometheus, Grafana, Git, Linux" />
</p>

## 🧠 Notes from production

<sub>Things I write down so I only have to learn them once.</sub>

| | |
|---|---|
| 🔴 **A red pipeline doesn't mean nothing shipped.** | If only the last step (say, tagging) failed, the image, the chart and the GitOps commit may already be out. Check what got published before you hit *rerun*. |
| 📉 **`ORDER BY id DESC LIMIT n` is not a sample.** | The highest ids are the newest rows — exactly the ones your background jobs haven't reached yet. Measure the whole table, then break it down by creation date. |
| ↩️ **Every data fix ships with its undo.** | A rollback script, plus the exact expected output of every step. If the output looks different, stop. |
| 🔍 **Production is for verifying, not for discovering.** | Read-only checks in prod; experiments belong in pre-prod. |
| 🔒 **Permissions fail closed.** | If the permission state isn't loaded yet, render nothing — not the button, not the fallback. |
| ⏱️ **The build is a gate, not a feedback loop.** | Batch your edits, think, then build once before you commit. |
| 🧪 **"It's unused" needs two proofs.** | Check the read replica *and* every write path before deleting anything. |

## ⚙️ How I like to work

- Small, reviewable diffs — every changed line should trace back to the request.
- Measure first, then decide. Numbers beat hunches, especially at 2 AM.
- Automate the boring parts, and let agents do the busywork — but keep a human on the merge button.

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="exit 0 · thanks for stopping by" />
</p>
