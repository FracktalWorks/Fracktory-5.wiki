## # 🔄 Updating to the Latest Version of Ultimaker Cura (for Fracktory)

## 1. Locate the Release

Go to the Ultimaker Cura repository: [UM Cura Repo](https://github.com/Ultimaker/Cura) and open the release you want to update Fracktory to.

<img src="docs/cura_repo_version.png" alt="Cura Repo Release" width="600"/>

## 2. Open the Commit

Open the commit associated with the selected release.

<img src="docs/cura_release_commit.png" alt="Release Commit" width="600"/>

## 3. Note the Branch and Tag

Identify the branch and tag associated with the commit.  
In the example below, the branch is `5.9` and the tag is `5.9.1-RC3`.

<img src="docs/branch-tag.png" alt="Branch and Tag" width="600"/>

## 4. Checkout Upstream Branch in GitHub Desktop

In GitHub Desktop, select the upstream branch.  
If you don’t see it, click "Fetch" to update.

<img src="docs/open_upstream_branch.png" alt="Open Upstream Branch" width="600"/>

## 5. Create a Branch from the Tagged Commit

Navigate to the commit history of that branch and find the tagged commit from step 3.  
Right-click on it and select "Create branch from commit".

<img src="docs/navigate_history.png" alt="Navigate History" width="600"/>
<img src="docs/create_branch_from_commit.png" alt="Create Branch" width="600"/>

Create a new branch named like `Fracktory-5.6.0`.

<img src="docs/create_branch.png" alt="New Branch" width="600"/>

## 6. Switch & Publish the Branch

Switch to the new branch and publish it to GitHub.

<img src="docs/switch_branch.png" alt="Switch Branch" width="600"/>
<img src="docs/publish_branch.png" alt="Publish Branch" width="600"/>

## 7. Clean Up Unnecessary Files

Delete files that could cause merge conflicts:
- Delete all 3rd party printer profiles in `resources/intents`, `quality`, `definitions`, and `variants`.
- Keep only core files like `fdmprinter`, `fdmextruder`.

Before deletion:

<img src="docs/resources_old.png" alt="Old Resources" width="600"/>

After deletion:

<img src="docs/resources_new.png" alt="Cleaned Resources" width="600"/>

## 8. Merge the Previous Fracktory Branch

Merge the previous Fracktory version branch into the new one.
Use **squash and merge** for simplicity.

<img src="docs/merge.png" alt="Merge Previous Branch" width="600"/>
<img src="docs/previous_branch.png" alt="Previous Fracktory Branch" width="600"/>

## 9. Resolve Conflicts

Use GitHub Desktop and VS Code to resolve merge conflicts.

<img src="docs/resolve_github.png" alt="Resolve in GitHub Desktop" width="600"/>
<img src="docs/resolve_vscode.png" alt="Resolve in VS Code" width="600"/>

## 10. Update `conandata.yaml`

Update with the latest versioning from the current Cura release.
Comment out the requirements to avoid installer overrides.

<img src="docs/conan.png" alt="Conan Data" width="600"/>

## 11. Update `latest.json`

Edit `latest.json` in the `Fracktory-5` folder using the same version info from `conandata.yaml`.

<img src="docs/latest_json.png" alt="Latest JSON" width="600"/>

## 12. Update GitHub Actions Workflow

Update `cura-installer-windows.yml` with the latest version numbers for Fracktory and CuraEngine.

> ⚠️ You may also need to update build environment dependencies (like Conan, Python, GitHub runner).

<img src="docs/application_version.png" alt="Application Version" width="600"/>

## 13. Change Default Branch

Set the new branch as the default on GitHub:  
[Change Default Branch](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/changing-the-default-branch)

<img src="docs/change_default.png" alt="Change Default" width="600"/>

---

# ⚙️ Update CuraEngine

## 1. Repeat Steps for CuraEngine

Follow the same process (branching, cleaning, merging) for CuraEngine.

<img src="docs/cura_engine_upstream_branch.png" alt="CuraEngine Upstream" width="600"/>
<img src="docs/cura_engine_create_branch.png" alt="Create CuraEngine Branch" width="600"/>
<img src="docs/name_engine.png" alt="Name CuraEngine Branch" width="600"/>
<img src="docs/engine_publish_branch.png" alt="Publish Engine Branch" width="600"/>
<img src="docs/engine_merge.png" alt="Merge Engine" width="600"/>
<img src="docs/previous_engine.png" alt="Previous Engine Branch" width="600"/>
<img src="docs/default_engine.png" alt="Set Default Engine Branch" width="600"/>

---

# 🧪 Final Build & Installer Steps

## 1. Compile Fracktory and CuraEngine

Follow the guide in `Installation/Compilation`.  
Build environment dependencies may need to be updated—refer to [Running Cura From Source](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source).

## 2. Update GitHub Actions

If needed, update workflows in `.github/workflows/cura-installer-windows.yml` for compatibility.

Reference:  
[Cura Windows Installer Workflow](https://github.com/Ultimaker/cura-workflows/blob/main/.github/workflows/cura-installer-windows.yml)

---

> ✅ **Done!** Fracktory is now updated to the latest Cura release. 🎉
