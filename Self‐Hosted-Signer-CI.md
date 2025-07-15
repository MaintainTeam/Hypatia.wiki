### Current Setup
- Databases updates in GitHub and Codeberg CI every 2 day and publish unsigned databases to `unsigned` branch in each platform. And self-hosted CI (Forgejo/Forgejo Actions) get databases from this branches and signs databases. Later push to pages/gh-pages branch. Then both platform create a static website.
- Forgejo instance hosted by me in Türkiye

### How to create a Signer CI 
I have been asked for sharing self-hosted CI. I do not want to make self-hosted signing repo public for security resasons`*`. But It would be good to share a mini documentation here about how to set up a self-hosted signing CI. 

Steps:
1. get content from unsigned branch of selected provider. 
2. get gpg key secrets
3. (optional) generate public information (such as key id & signer)
4. for each file sign them with gpg and `--detach-sig` argument
5. (optional) create index file for front-end
6. deploy all files to dedicated branches for each provider (gh-pages for github, pages for codeberg)

`*` It should not a problem for (even paranoid) users since every changed thing is visible via commits in both providers 🤞🏻 