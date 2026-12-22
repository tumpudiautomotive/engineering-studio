# Engineering Studio — static website

## Publish on GitHub Pages

1. Extract this ZIP.
2. Create or select a GitHub repository for the landing page.
3. Upload the extracted files and the assets directory to the root of the repository (not the ZIP itself).
4. In Settings > Pages, select Deploy from a branch, choose main and /(root), then Save.
5. Open the URL shown by GitHub Pages after deployment.

No Node.js, backend, build process, database or dependencies are required.

## Login destination

Edit app.js and set the LOGIN_URL constant to the deployed Engineering Studio login page URL.
Leave it empty until the portal is ready. The landing page will show an explanatory dialog instead.
Never embed an MCP access credential, API key or user password in this static website.

The website is a public product introduction. The actual Engineering Studio beta access and account security must be enforced by the separate application backend. The beta notice is informational only.

## Custom domain (optional)

Configure your chosen custom domain in the repository's Pages settings, then update DNS using GitHub's official instructions. No domain is preset in this ZIP.

Docs: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Contact

All email links open the visitor's mail client with info@tumpudi.in as the recipient.
