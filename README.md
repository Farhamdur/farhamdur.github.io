# Md Farhamdur Reza’s academic website

This is a static GitHub Pages site. The HTML pages, stylesheet, JavaScript, images, and public CV are the site. Editing a page does not require a build.

## Open the desktop project

Extract the entire ZIP and open the farhamdur.github.io folder in VS Code using **File → Open Folder**. This copy includes Git metadata, the original main branch, and a local review branch named academic-profile-update. Keep the hidden .git folder with the project. The origin is the existing GitHub repository.

To preview, open the VS Code terminal in the project folder and run:

    python3 -m http.server 8000 --bind 127.0.0.1

Visit http://localhost:8000 and follow the navigation. On Windows, use py in place of python3. Stop the server with Ctrl+C. Opening index.html directly also works for a quick look at the homepage. Use the local server to check navigation and the PDF.

## Review and publish this revision

1. In the terminal run git status -sb to confirm you are on academic-profile-update. Run git diff --stat main...HEAD for a summary. Use VS Code’s Source Control graph or git diff main...HEAD to review the committed revision.
2. Review Home, Publications, the downloadable CV, and Contact. Check the site at a narrow width and with a keyboard. Confirm publication statuses, affiliation dates and the public email.
3. When ready, push only the review branch using git push -u origin academic-profile-update. Git may ask you to sign in to your GitHub account.
4. On GitHub create a pull request with base main and compare academic-profile-update. Review it and merge when ready to update the live website. After Pages finishes deployment, inspect the live homepage and CV.

This desktop copy starts with a short local history. To retrieve earlier history and remote branches later, run git fetch --unshallow origin once.

## Future updates with an AI assistant

After the previous pull request has been merged, start from the latest main:

    git switch main
    git pull --ff-only origin main
    git switch -c update/new-publication

Choose a fresh branch name for each update. Give an AI assistant in VS Code the official paper, DOI or award record, the proposed status and the date. In a separate chat without desktop access, attach the current project ZIP or point the assistant to the current repository and branch. Review the changes locally, commit on the review branch, push that branch and open a pull request.

For example: “Our paper now has final volume and page numbers. Use this DOI to update the existing record in publications.html and docs/resume.tex, rebuild docs/resume.pdf, and check whether Home or News needs changing. Show me the diff and leave publication to me.”

| Update | Files to check |
|---|---|
| Publication status or bibliographic details | publications.html, docs/resume.tex and docs/resume.pdf. Check index.html, news.html and research.html for featured mentions. |
| Research project or public code release | research.html and the related record in publications.html. Check links as a signed-out visitor. |
| Appointment or new professional address | index.html, its Person JSON-LD, news.html, contact.html, shared footer text in all HTML pages and the CV. |
| Teaching, mentoring or recognition | teaching.html, the CV and news.html for significant milestones. |
| New page or design change | Navigation in every HTML file, sitemap.xml, assets/css/styles.css and assets/js/app.js as applicable. |

For the CV, edit docs/resume.tex and compile with Tectonic using tectonic docs/resume.tex. Overleaf also supports the source. Download the resulting PDF as docs/resume.pdf. Keep the previous revision in Git. Verify that all pages, links and fonts render in the exported document.

The December 2026 revision uses month-level dates for the Northeastern appointment. Add a subsequent RUET appointment once its official title and start date are confirmed. Link CRJ code when the repository becomes publicly accessible.
