# Launching the Outervision website

This guide takes you from these files to a live website you can edit in your browser.
It takes about 30–45 minutes the first time. Everything here is free except your domain name.

You will set up three things:

| What | What it does | Cost |
|---|---|---|
| **GitHub** | Stores the website's files and keeps a history of every change | Free |
| **Netlify** | Puts the website online, runs the contact form | Free |
| **Your domain** (e.g. outervision.studio) | Your web address | About $10–40 a year |

---

## Step 1: Put the files on GitHub

1. Go to **github.com** and create a free account.
2. Click the **+** in the top-right corner, then **New repository**.
3. Name it `outervision`. Leave it **Public** or choose **Private** (both work). Click **Create repository**.
4. On the next page, click the link **uploading an existing file**.
5. Open the `outervision` folder on your computer, select **everything inside it** (the `admin`, `content` and `images` folders and all the files), and drag it all into the GitHub page.
6. Click **Commit changes**.

## Step 2: Tell the admin dashboard where your files are

Already done: the dashboard is set up for the repository `outervisionstudio/outervision`. If you ever rename the repository or move it to another account, change the `repo:` line near the top of `admin/config.yml` to match.

## Step 3: Put the site online with Netlify

1. Go to **netlify.com** and click **Sign up**, then choose **Sign up with GitHub**.
2. Click **Add new site**, then **Import an existing project**, then **GitHub**.
3. Choose the `outervision` repository.
4. Under **Base directory**, type `outervision` (the site's files live in that folder of the repository). Leave everything else empty, then click **Deploy**.
5. After a minute you get a web address like `something-random.netlify.app`. Open it: that's your live site.
6. Under **Site configuration → General → Site details → Change site name**, you can rename it, e.g. `outervision.netlify.app`.

## Step 4: Turn on the contact form

1. In Netlify, open your site, then **Forms** in the left menu.
2. Click **Enable form detection**, then go to **Deploys** and click **Trigger deploy → Deploy site** so Netlify finds the form.
3. Back in **Forms**, click **Form notifications → Add notification → Email notification** and enter the email address where messages should arrive.

Messages people send from the site now land in that inbox, and you can also see them all under **Forms** in Netlify.

## Step 5: Let the admin dashboard log in

This connects the dashboard to GitHub so it can save your changes.

**5a. Create a GitHub login app**

1. On GitHub, click your profile picture → **Settings** → **Developer settings** (bottom of the left menu) → **OAuth Apps** → **New OAuth App**.
2. Fill in:
   - **Application name:** Outervision admin
   - **Homepage URL:** your Netlify address, e.g. `https://outervision.netlify.app`
   - **Authorization callback URL:** `https://api.netlify.com/auth/done`
3. Click **Register application**.
4. Copy the **Client ID**. Then click **Generate a new client secret** and copy that too. (Keep the secret private.)

**5b. Give those to Netlify**

1. In Netlify, open your site → **Site configuration** → **Access & security** → **OAuth**.
2. Under **Authentication providers**, click **Install provider**, choose **GitHub**, and paste the Client ID and Client secret.
3. Save.

## Step 6: Start editing

1. Go to `https://your-site-address/admin`
2. Click **Login with GitHub** and approve.
3. You'll see **Studio** with these sections:
   - **Blog posts**: click **Add post** to write a new one. New posts go to the top.
   - **Projects and photo albums**: edit projects and upload photos into each project's album.
   - **Portfolio (past work)**: add finished work for clients, with a film link, photos and the story behind it.
   - **Videos**: add a video by pasting its YouTube or Vimeo link. The first video is the big one on the home page.
   - **Ship's log**: news, casting calls, job openings, events.
   - **Crew**: names, bios and portraits.
   - **Home page and contact details**: tagline, statements, services and email addresses.
4. Click **Publish** (top right). The live site updates within about a minute.

**Tip:** when your real content is in, clear the **Sample-content notice** field under *Home page and contact details* so the "sample content" note disappears.

## Step 7: Connect your own domain

1. Buy your domain from any registrar (Namecheap, Cloudflare, GoDaddy, or directly in Netlify under **Domains**).
2. In Netlify: **Domain management → Add a domain**, type your domain, and follow the instructions. Netlify tells you exactly which settings to change at your registrar.
3. Netlify sets up the padlock (HTTPS) automatically.
4. Go back to your GitHub OAuth app (Step 5a) and change the **Homepage URL** to your new domain.

## Adding team members (e.g. PhanJ)

1. They create a free GitHub account.
2. In your GitHub repository: **Settings → Collaborators → Add people**, enter their username.
3. Once they accept, they can log in at `/admin` just like you.

## Good to know

- **Photo sizes:** keep photos under about 2 MB each (2000 px wide is plenty) so pages load fast.
- **Videos** are hosted on YouTube or Vimeo, not on your site. That keeps the site fast and free. Upload a video there first, then paste the link into the dashboard.
- **Nothing is ever lost.** Every change is saved in GitHub's history, so an older version can always be brought back.
- **Design changes** (layout, colours, new sections) are made in the code. Ask Claude and upload the new files to GitHub, or let Claude walk you through it.
