# Publish to GitHub (manual route)

GitHub was disabled in the user's Fabric Git integration settings. Fabric Deployment Pipelines are **not** GitHub publishing.

1. Review this package and replace placeholders with your real screenshots and exports.
2. Create a public repository at [GitHub](https://github.com/new) named `microsoft-fabric-weather-elt`.
3. Choose **Add file → Upload files** and upload the **contents** of this package, preserving folders. Alternatively use Git locally:

```bash
git init
git add .
git commit -m "Document Microsoft Fabric weather ELT project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/microsoft-fabric-weather-elt.git
git push -u origin main
```

4. Open the README on GitHub and verify Mermaid diagrams render.
5. Add actual pipeline and Dataflow item definitions only if you can safely export them from Fabric. Do not pretend documentation is a deployable item export.
6. Add sanitized screenshots of the pipeline, Lakehouses, Dataflow steps, and run monitoring.
7. Review all files for secrets, tokens, IDs, credentials, and organization-specific information before making the repository public.

Fabric Git integration can be used later if GitHub becomes available in your tenant. A Fabric Deployment Pipeline is for Dev/Test/Prod promotion, not GitHub publishing.
