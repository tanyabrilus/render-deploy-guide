# Deploy your first web service on Render

Get a sample Python app running at a public URL in about 10 minutes, with no code and no cost.

**Live example:** https://tanya-hello-world.onrender.com

## What you'll deploy

Render's [flask-hello-world](https://github.com/render-examples/flask-hello-world) sample: a small Flask app that returns `Hello, World!`. Render pulls the code from GitHub, installs its dependencies, starts it, and gives it a URL.

## Before you begin

You need a Render account. Sign up free at [render.com](https://render.com) by selecting **Get started**.

You don't need a GitHub account for this guide, because the sample code is in a public repository.

## Step 1: Create a web service

1. In the Render dashboard, open the **Create a new Service** page.
2. Under **Web Services**, select **New Web Service**.

Web services run dynamic apps like full-stack sites and API servers. Use a **Static Site** instead for plain HTML or frontend-only projects.

## Step 2: Connect the sample code

1. Under **Source Code**, select the **Public Git Repository** tab.
2. Paste this URL: `https://github.com/render-examples/flask-hello-world`
3. Select **Connect**.

Render detects that the app uses Flask and fills in most settings for you.

## Step 3: Configure the service

| Setting | Value |
|---|---|
| **Name** | A unique name, like `yourname-hello-world`. This becomes part of your URL. |
| **Language** | `Python 3` (autofilled) |
| **Build Command** | `pip install -r requirements.txt` (autofilled) |
| **Start Command** | `gunicorn app:app` (autofilled) |

Check that the autofilled values match the table before you continue.

## Step 4: Choose the free instance

Under **Compute**, select **$0 / month**.

> **Important:** Render preselects a paid plan ($7/month). Select the free option yourself, then confirm that the **Selected** line reads `$0 / month`.

## Step 5: Deploy

1. Skip **Environment Variables**. This app doesn't use any. If an empty row appears, delete it with the trash icon.
2. Select **Deploy web service**.

Render shows the deploy status as it moves from **Building** to **In progress** to **Deploy succeeded | Live**. The first deploy usually takes a few minutes.

> **Tip:** If the status seems stuck, refresh the page. The dashboard doesn't always update by itself, especially on mobile.

## Step 6: Open your app

On your service's page, select the URL under the service name: `https://<your-service-name>.onrender.com`

The page shows `Hello, World!`. Your app is live.

## About free instances

Free instances **spin down after a period of inactivity**. The next request wakes the service, which can take **50 seconds or more**. That's fine for samples and experiments. For apps that need to respond instantly, upgrade to a paid instance.

## Troubleshooting

| Problem | What to do |
|---|---|
| Status stays on **In progress** | Refresh the page, or open your URL directly. The deploy may already be live. |
| Deploy shows **Failed** | In the left menu, select **Logs** and read the last few lines for the error. |
| URL takes a long time to load | The free instance is likely waking up. Wait up to a minute, then refresh. |

## Next steps

- Fork the sample repository on GitHub, edit `app.py`, and connect your fork to see Render redeploy on each change.
- Explore the [Render docs](https://render.com/docs) to add a database, background workers, or a custom domain.
