# FAQ: How to simply fork the Wiki page:

1. Fork fire-eggs/CivOne
2. Fork wiki repository with provided link bellow the sidebar

    git clone https://github.com/fire-eggs/CivOne.wiki.git
    cd CivOne.wiki

3. Create Home page in yours Wiki tab to initialise wiki's repository
4. Add remote

    git remote add your_github_nickname https://github.com/your_github_nickname/CivOne.wiki.git

5. Force Push fire-eggs's wiki pages into your repository

    git push your_github_nickname main --force

6. Now You can make any changes and commit them
7. Create issue about your changes and put link to your wiki's repository.<br/>
Contributor (fire-eggs) will merge your changes with main repository.

## Wiki's structure

To avoid issues on some OS, we use `~` as folder separator and `-` to replace spaces in file names.

    npx github-wiki-sidebar

Read more about [github-wiki-sidebar](https://github.com/adriantanasa/github-wiki-sidebar/wiki)
