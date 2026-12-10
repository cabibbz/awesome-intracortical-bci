# Contribution guidelines

Thanks for helping keep this list useful. Open a pull request that edits `README.md`. If you would rather not open a pull request, use the [Suggest a resource](https://github.com/cabibbz/awesome-intracortical-bci/issues/new?template=suggest-a-resource.yml) form instead.

## What belongs here

- Data or code for **implanted** brain-computer interfaces: intracortical arrays, microwires, human Neuropixels, ECoG, sEEG or endovascular devices.
- It must be **publicly downloadable**. Data available only on request, and closed-source software, do not qualify. Code without a license file is accepted, since many paper repos have none, but say so if it matters.
- Non-invasive (EEG, MEG, fNIRS, EMG) resources belong in the lists under Related lists, unless they are mainly about implanted BCIs.

## How to add an entry

- One entry per line, in this form: `- [Name](link) - Description.`
- Put it in the most specific section, at the end of that section's list.
- For a dataset, say what was recorded and from whom (participant code, species, task), and link the paper's code if there is any.
- For code, say which paper it reproduces, if any.
- Keep descriptions short and factual. No marketing language and no star counts, since they go stale.
- Link to the canonical source: the Dryad, DANDI, Zenodo or OpenNeuro landing page for data, and the GitHub repo for code.

## Before you open the pull request

- Check that every link works. The link-check workflow runs on each pull request and weekly.
- Search the list to make sure the entry isn't already there.
- Use one pull request per entry, or per small group of related entries.
