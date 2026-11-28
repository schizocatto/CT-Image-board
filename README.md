# CT Image Board

Six members share one page. GitHub Pages uses Jekyll to insert the six files in
`_includes/` into `index.html` when it publishes `main`. Each member owns the
file matching their branch, from `member-01` to `member-06`.

## Make your three commits

The example uses member 01. Substitute your assigned two-digit number throughout.
Clone the repository and switch to your branch:

    git clone https://github.com/schizocatto/CT-Image-board.git
    cd CT-Image-board
    git switch member-01

1. Open `_includes/member-01.html` in a text editor. Replace “Member 01” inside
   the heading with your display name. Save, then run:

       git add _includes/member-01.html
       git commit -m "Add my display name"

2. Write your post inside the paragraph. For an image post, put your picture in
   `assets/images/` with your member number in its filename. Replace the paragraph
   with the example image tag, remove its comment markers, match the filename
   (including its extension), and describe the picture in the alt attribute. Save:

       git add _includes/member-01.html assets/images/
       git commit -m "Add my board post"

3. Write a caption inside `<figcaption>` explaining why you chose the image or
   text. Save, commit and push:

       git add _includes/member-01.html
       git commit -m "Caption my board post"
       git push -u origin member-01

Open a pull request on GitHub from your branch into `main`. Check that its
Commits tab shows at least three of your own commits. Choose **Create a merge
commit** when merging so the individual commits appear in the history of
`main`. Pages rebuilds after each merge.

## Preview and hosting

Open your member HTML file directly in a browser to read your draft text.
For the assembled board and correct image paths, use the published site or
run `jekyll serve` from the repository root if Jekyll is installed.

The owner enables **Settings → Pages → Deploy from a branch → main → / (root)**.
For shared branches, invite teammates under **Settings → Collaborators**.
