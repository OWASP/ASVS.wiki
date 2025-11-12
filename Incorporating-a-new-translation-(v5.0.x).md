# Process to merge a translation.

## Getting the translation into the main repository

1. Bring the markdown translation into a branch within the main ASVS repository (based on the translated branch which should be the latest stable branch, currently [v5.0.0](https://github.com/OWASP/ASVS/tree/v5.0.0)) and open a pull request against the translated branch. This new branch in the ASVS repository will be referred to as the "translation branch".

## Perform initial checks and output creation

2. Make sure that the "Markdown Linter" and "URL Checker" GitHub Actions are passing and that there are no merge conflicts. If there are problems with any of these, this should be rectified now.

3. Manually run the [Validate Translation](https://github.com/OWASP/ASVS/actions/workflows/validate_translation.yml) GitHub Action with the translation branch specified and the relevant folder specified and make sure any failures are addressed. 

4. Manually run the [Generate 5.0 Outputs](https://github.com/OWASP/ASVS/actions/workflows/create-5.0-outputs.yml) GitHub Action, with the translation branch specified and the relevant folder specified and review the outputs to ensure they seem to make sense.

## Actions to perform on the translation branch.

5. Create a docs_xx folder under the 5.0 folder where xx is the translation code

6. Download the artifacts created by the Generate 5.0 Outputs job and store them in the docs_xx folder with the exception of the PDF output which should go in the folder above.

## First merge into the translated branch

7. If all GitHub Actions are passing, this translated branch can be squash and merged in to the translated branch.

## Prepare changes that will be relevant for both the translated branch and also the main branch

8. Create a branch from the main branch, which will now be known as the "metadata branch" and open a pull request against the main branch.

9. In this metadata branch:

    a. Update `5.0/languages.txt` with the new language code added.

    b. Update `CONTRIBUTING.md` (under "Translations" section) to move the translation from in progress to complete for the relevant version.

    c. Update `README.md` (under "Translations" section) with the details of the new translation and the associated contributors.

10. If the spelling GitHub action is failing after this, update the `.github/workflows/config/local-custom.txt` folder with any new spelling failures.

11. At this point all GitHub Actions should be passing. If that is not the case, this should now be rectified.

12. If all GitHub Actions pass, the pull request should be squashed and merged.

13. In a local checkout of the ASVS folder, run: `npx backport -b v5.0.0 --multiple --all` ([Install and configure](https://github.com/sorenlouv/backport?tab=readme-ov-file#quick-start) the `backport` tool if you have not already done so)

14. Pick the squashed commit to apply back to the 5.0.0 branch.

15. Add translation details to the public ASVS website [via this page](https://github.com/OWASP/www-project-application-security-verification-standard/blob/master/info.md).