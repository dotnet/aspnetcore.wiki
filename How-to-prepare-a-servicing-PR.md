When preparing a fix for a patch release, there are certain steps the engineers have to follow.
This document details these steps and calls out ways to simplify the PR creation.

1. Work on a fix on a feature branch off of the release branch you're targeting your fix for. (i.e. for 5.0 that will be `release/5.0`).
2. When the changes are ready, create the PR using the following template: [https://aka.ms/aspnet/servicing/template](https://aka.ms/aspnet/servicing/template)
  - to simplify this step and avoid manual copy-pasting of the template, you can add the `template=servicing.md` query string parameter at the PR creation step as depicted here:
    <img src="https://user-images.githubusercontent.com/34246760/103686834-3e81da80-4f44-11eb-9cc5-755b5ab1c7e3.png" width=600px />

  - manually add the `&template=servicing.md` to the query and you will see this view instead:
    <img src="https://user-images.githubusercontent.com/34246760/103687043-7ee15880-4f44-11eb-878e-0722551512a9.png" width=600px />

  - fill in all the required information in the template and create the PR
3. Apply the `Servicing-consider` label and set the target milestone
