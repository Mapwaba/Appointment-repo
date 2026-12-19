# Deploying the frontends to Vercel

The three apps deploy as **three Vercel projects from this one repo**. Each project uses a different Root Directory. They all call the API on Railway (`*.api.landadoc.fr`), so set that up first by following [DEPLOY-RAILWAY.md](https://github.com/Mapwaba/Medical-api-repo/blob/main/DEPLOY-RAILWAY.md) in Medical-api-repo.

## Create the three projects

Do this three times, once per row: **Add New → Project → import `Mapwaba/Appointment-repo`**.

| Project name | Root Directory | Resulting URL |
|---|---|---|
| `landadoc-patient` | `src/Frontend/Patient` | https://landadoc-patient.vercel.app |
| `landadoc-doctor` | `src/Frontend/Doctor` | https://landadoc-doctor.vercel.app |
| `landadoc-admin` | `src/Frontend/Admin` | https://landadoc-admin.vercel.app |

For each project:
- Set **Root Directory** to the folder in the table. Click **Edit** next to it on the import screen.
- Set **Framework Preset** to **Other**, and leave the build and output settings empty. The `vercel.json` in each app folder provides them.
- Keep **Include files outside the root directory** turned on (it's the default). The build needs `src/Frontend/LandaDoc.Frontend.Shared`, `src/LandaDoc.Shared` and `deploy/`.
- Click **Deploy**.

The build script [deploy/vercel/build.sh](deploy/vercel/build.sh) runs for each app. It installs the .NET 9 SDK (about a minute), publishes the app, and replaces `appsettings.Production.json` with [deploy/vercel/appsettings.Production.json](deploy/vercel/appsettings.Production.json). That file holds the API addresses (`https://<service>.api.landadoc.fr/`).

## Connect the apps to the API

The API only accepts browser calls from the origins it knows about. The `landadoc.fr` addresses are built into the backend. For the `vercel.app` ones, each Railway service has these variables (part of the common block in DEPLOY-RAILWAY.md):

| Key | Value |
|---|---|
| `Cors__AllowedOrigins__0` | `https://landadoc-patient.vercel.app` |
| `Cors__AllowedOrigins__1` | `https://landadoc-doctor.vercel.app` |
| `Cors__AllowedOrigins__2` | `https://landadoc-admin.vercel.app` |

Use the real URLs if Vercel gave a project a different one. `Frontend__PatientBaseUrl` on the Railway **landadoc-payment** service is `https://www.landadoc.fr`, where Stripe sends patients back after they pay.

The apps are also served from LandaDoc's own domain (`www.landadoc.fr`, `doctor.landadoc.fr`, `admin.landadoc.fr`); see [CUSTOM-DOMAIN.md](CUSTOM-DOMAIN.md).

## Redeploying

Every push to `main` rebuilds all three projects. To rebuild only the app that changed, go to each Vercel project's **Settings → Git → Ignored Build Step** and use:

```
git diff HEAD^ HEAD --quiet -- . ../LandaDoc.Frontend.Shared ../../LandaDoc.Shared ../../../deploy
```
