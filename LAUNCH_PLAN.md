# Artist Website Launch Plan

This guide is written for a beginner-friendly launch process. The website is a static site, which means it does not need a complicated server setup. The main tasks are:

1. Confirm who owns and controls the domain
2. Choose a hosting provider
3. Upload the website
4. Point the domain to the live site
5. Test everything before announcing it

## 1. What Information We Need From The Artist

Before launch, gather the following:

- The exact domain name
  Example: `artistname.com`
- Any emails or receipts related to the domain purchase
- The name of any platform the artist may have used
  Examples: GoDaddy, Namecheap, Squarespace, Google Domains, Wix, Bluehost
- Whether anyone else helped buy or set up the domain
  Example: manager, assistant, developer, family member
- Whether the artist already has a hosting account
- Whether the artist already has a website live on the domain
- Whether the artist has login access to:
  - the domain account
  - the DNS settings
  - the current hosting platform, if one exists
- The preferred email address for website and hosting access

If the artist does not know these answers yet, that is normal. We can still work through it step by step.

## 2. How To Identify The Domain Registrar

The registrar is the company where the domain was purchased or is currently managed.

### Easiest starting point

Ask the artist to search their email inbox for:

- `domain`
- `receipt`
- `renewal`
- `ICANN`
- the exact domain name
- `GoDaddy`
- `Namecheap`
- `Squarespace`
- `Wix`
- `Bluehost`
- `HostGator`
- `IONOS`

### If email search does not help

Use a WHOIS lookup tool to inspect the domain:

- [ICANN Lookup](https://lookup.icann.org/)
- [Whois.com](https://www.whois.com/whois/)

What to look for:

- Registrar name
- Nameservers
- Domain status
- Expiration date

Important note:

- WHOIS may not always show every detail clearly because of privacy protection
- Even if the owner details are hidden, the registrar or nameserver information usually gives us a strong clue

### Nameserver clues

Sometimes the nameservers reveal where the domain is managed:

- `nsXX.domaincontrol.com` often means GoDaddy
- `dns1.registrar-servers.com` often means Namecheap
- `ns-cloud-*.googledomains.com` may point to Google Domains or Squarespace-managed domains
- `dns*.p*.nsone.net` and similar can indicate managed DNS providers
- `ns1.bluehost.com` may indicate Bluehost

If needed, we can identify the likely registrar first, then ask the artist to try password resets on that provider.

## 3. Hosting Options For A Static Website

This site only uses:

- `index.html`
- `styles.css`
- `script.js`
- images and other static assets

That means it can be hosted on simple static hosting platforms.

Common options:

- Vercel
- Netlify
- GitHub Pages
- Cloudflare Pages
- Shared hosting with a file upload panel

### What matters most

For this project, the hosting should be:

- easy to use
- beginner-friendly
- low-cost or free to start
- reliable
- easy to connect to a custom domain
- easy to update later

## 4. Recommended Option: Vercel Or Netlify

Both are good choices for this website.

### Recommended default: Netlify

Netlify is often easiest for very simple static sites because:

- it supports drag-and-drop deployment
- it has a clear custom domain setup flow
- it is friendly for non-technical users
- it works well even without a full coding workflow

### Also recommended: Vercel

Vercel is also excellent because:

- it is polished and fast
- custom domain connection is straightforward
- redeployments are simple
- it is great if the site later grows into a larger project

### Simple recommendation

- Choose Netlify if the artist wants the easiest beginner-friendly deployment path
- Choose Vercel if the team may want a more developer-oriented workflow later

If there is no strong preference, Netlify is the easiest first launch choice for this specific static site.

## 5. Step-By-Step Deployment Checklist

This assumes we are using Netlify or Vercel.

### Phase 1: Confirm access

1. Confirm the exact domain name
2. Identify the registrar
3. Confirm the artist can log into the registrar account
4. Confirm we can reach the DNS settings
5. Decide whether to use Netlify or Vercel
6. Create a new hosting account under the artist's ownership if one does not already exist

### Phase 2: Prepare the website files

1. Finalize the website content
2. Replace placeholder text, images, social links, music links, and booking email
3. Test the site locally
4. Confirm all files are organized clearly
5. Make sure the main files are present:
   - `index.html`
   - `styles.css`
   - `script.js`
   - image assets

### Phase 3: Deploy the site

For Netlify drag-and-drop:

1. Log into Netlify
2. Create a new site
3. Drag the project folder or upload the website files
4. Wait for the temporary Netlify URL to go live
5. Open the temporary URL and test the site

For Vercel:

1. Log into Vercel
2. Create a new project
3. Upload or import the site files
4. Deploy
5. Open the temporary Vercel URL and test the site

### Phase 4: Connect the custom domain

1. In the hosting dashboard, add the custom domain
2. Follow the platform prompts for DNS setup
3. Log into the domain registrar account
4. Update the DNS records exactly as instructed
5. Save the DNS changes
6. Wait for DNS propagation
7. Test both:
   - `artistdomain.com`
   - `www.artistdomain.com`

### Phase 5: Final testing

1. Check the homepage on desktop
2. Check the homepage on mobile
3. Test all navigation links
4. Test all music links
5. Test all social links
6. Test video embeds
7. Confirm images load correctly
8. Confirm HTTPS is active
9. Confirm the correct domain is displayed in the browser

## 6. What DNS Records May Need To Be Changed

The exact records depend on the host, but these are the most common ones.

### Common DNS records

- `A` record
  Points the main domain to an IP address
- `CNAME` record
  Points one hostname to another hostname
- `TXT` record
  Sometimes used for verification

### Common setup pattern

For the root domain:

- `@` may use one or more `A` records

For the `www` version:

- `www` often uses a `CNAME`

### Example scenarios

Netlify may ask for:

- an `A` record for `@`
- a `CNAME` record for `www`

Vercel may ask for:

- an `A` record or platform-specific target for `@`
- a `CNAME` for `www`

Important:

- Always use the exact DNS values provided in the hosting dashboard
- Do not guess the DNS values
- Do not delete unrelated records unless we are certain they are not needed

### DNS timing

DNS changes may work in minutes, but can also take up to 24 to 48 hours in some cases.

## 7. What Access We Should Ask For Without Taking Ownership

The goal is to help the artist launch the site while keeping control in the artist's hands.

Preferred approach:

- The artist owns the domain account
- The artist owns the hosting account
- The artist keeps the billing relationship
- The artist can add us as a collaborator where possible

Ask for:

- Collaborator or team access to hosting
  Example: Netlify team member or Vercel project access
- Temporary screen-sharing session for DNS changes if collaborator access is not possible
- Registrar dashboard access only if the artist is comfortable and only when needed
- Access to the brand assets and final content

Avoid:

- Buying the domain under our own account
- Moving the domain into our own account
- Taking over billing ownership
- Making ourselves the long-term sole admin

Best practice:

- Use the artist's email for the main hosting account
- Add our working email as a collaborator if the platform allows it
- Document every login location and every system used

## 8. Final Go-Live Checklist

Before launch:

- Domain registrar identified
- Domain login confirmed
- Hosting platform chosen
- Hosting account created under the artist's ownership
- Website deployed to a temporary URL
- Custom domain added in the hosting dashboard
- DNS records updated correctly
- SSL/HTTPS active
- Homepage loads on the live domain
- `www` version works correctly
- Mobile layout checked
- All social links verified
- All music links verified
- All video embeds verified
- Booking email verified
- All placeholder content removed
- Final approval received from the artist

After launch:

- Send the artist a summary of:
  - where the domain is managed
  - where the site is hosted
  - who has access
  - how to update the site
- Save screenshots of the DNS settings and hosting settings
- Store all account details in the artist's preferred secure location
- Set a reminder to check the site again 24 hours later

## Suggested First Message To The Artist

Here is a simple message we can send:

`Hi! To launch your website, I first need to confirm where your domain was purchased and whether you already have hosting. If you have any receipt emails, renewal notices, or login details related to your domain, please send those over. If not, no problem, we can identify it together and keep everything under your ownership.`
