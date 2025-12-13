# Deployment Guide

Your website is built with **Optimization-Free Static HTML/CSS**, which makes it incredibly resilient and easy to host. You do not need complex build servers or cloud infrastructure.

Here are the simplest ways to get it online:

## Option 1: Netlify Drop (Recommended - Fastest)
This requires no account setup to test, and is free (forever) for this type of site.

1.  **Open Browser**: Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2.  **Locate Folder**: Find your project folder on your Mac:
    `/Users/mayankbumb/Documents/consulting_website`
3.  **Drag & Drop**: Drag the **entire folder** directly onto the content area of the Netlify page.
4.  **Live**: Within seconds, it will give you a live URL (e.g., `https://funny-name-1234.netlify.app`).
5.  **Finish**: You can claim the site to keep it online permanently or connect a custom domain.

## Option 2: GitHub Pages (Best for Professionalism)
If you want a URL like `mayankbumb.github.io/consulting`, this is the standard path.

1.  Create a **New Repository** on GitHub.
2.  Upload your files (or push via terminal if you use Git).
3.  Go to **Repository Settings** -> **Pages**.
4.  Under "Branch", select `main` (or `master`) and click **Save**.
5.  Your site will be live in ~1 minute.

## Option 3: Local Sharing (Quick & Dirty)
Since this is a static site, you can simply **ZIP** the folder and email it to someone. They can unzip it and double-click `index.html` to view it exactly as it looks on your machine.
