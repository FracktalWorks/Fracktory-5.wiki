## Updating To latest Version of Ultimaker Cura
test Version of Ultimaker Cura:


1. Go to the Ultimaker Cura repository: [UM Cura Repo](https://github.com/Ultimaker/Cura) and open the release you want to update the Fracktory Version to:

![cura_repo_version](https://github.com/user-attachments/assets/d2768a22-266a-4138-8759-d384ff68c7c2)

2. Open the Commit associated with the release:

![cura_release_commit](https://github.com/user-attachments/assets/7141f22f-9eb5-43b6-ba23-8cb76bb3f04d)

3. Note the the branch and tag associated with the commit. in the below case the branch is 5.9 and the tag is 5.9.1-RC3

![branch-tag](https://github.com/user-attachments/assets/4bee88a3-e132-4b57-b0e7-4e895bb7b02e)


4. in Github Desktop, select the upsteam branch (since Fracktory is a fork of cura, you can open the cura branches directly) that we saw in step 3. in this case 5.9 or upstream/5.9. iuf you dont see the branch, click "Fetch" to get latest changes upstream.


![open_upstream_branch](https://github.com/user-attachments/assets/cd543aa5-6fb3-458c-bc8b-b491291df2d5)


5. Navigate to the commit history of that branch. find the commit that ahs the Tag we are looking for from step 3. Roght click and "create brach from commit"

![navigate_history](https://github.com/user-attachments/assets/67758698-d12a-40ae-a31e-49222e8e508c)

![create_branch_from_commit](https://github.com/user-attachments/assets/239ce399-b4c3-49d7-9686-a2855b345ed8)

5. Create a new branch on Fracktory-5 with the new version number like "Fracktory-5.6.0"

![alt text](create_branch.png)
![create_branch](https://github.com/user-attachments/assets/484c0226-f266-46ad-9063-131eeefedab4)

6. In github Desktop, switch to the new branch as well as publish it to cloud.

![switch_branch](https://github.com/user-attachments/assets/ca7c6cd5-baab-4a46-a58b-ef165d2ae5e9)

![publish_branch](https://github.com/user-attachments/assets/026b2e25-9248-40c0-83b6-eae2a536e87f)

5. Delete all the unnecessary files that will create merge conflicts: Delete all 3rd party printer profiles in intents, quality, definitions and variants in the "resources" folder. Careful not to delete core files file fdmprinter, fdmextruder.

This is what it might look like before deleting:

![resources_old](https://github.com/user-attachments/assets/99fe83ed-9b84-4550-9284-ff88fc90743a)

After deleting only the core resource files are left:

![resources_new](https://github.com/user-attachments/assets/4024d2f3-d0ca-4539-8a3c-641225e86569)

6. Merge the previous release branch version of Fracktory 5 into current branch. Squash and merge into a simple commit for simplicity. 


![merge](https://github.com/user-attachments/assets/8e428bf1-6359-46d5-9db1-f902bc7067e5)


![previous_branch](https://github.com/user-attachments/assets/b72b106b-dff9-4818-ac58-3b385ad55ba8)

7. Resolve conflicts if any using github desktop & vscode source control.


![resolve_github](https://github.com/user-attachments/assets/33aa46d8-fb75-46c1-b0a3-f46b955129d6)


![resolve_vscode](https://github.com/user-attachments/assets/a27d3ee0-1012-47ce-9f4b-62c94b802fdb)

7. Update conandata.yaml with latest versioning from the "Current Change" i.e from the latest cura repo you just branched. but comment out the requirements like shown below to prevent the installer from overriding them



![conan](https://github.com/user-attachments/assets/f1c8eece-57c6-4d9f-98e9-bca79d0f12c5)

8. update `latest.json` file in `Fracktory-5` folder, copying from the latest Fracktory version in the conandata.yaml to have cura check for latest version available


![latest_json](https://github.com/user-attachments/assets/36f2fb0d-ce16-4af9-9238-62fef636841e)


9. Update guthub actions workflow `cura-installer-windows.yml` with latest verion numbers (like 5.9.1 in this case) for fracktory and Curaengine. You may need to deepdive into the installer in case github action, pyton version, conan etc. is updated upstream and the latest version needs updated build envoronment to compile. 


![application_version](https://github.com/user-attachments/assets/3885a6b3-9b86-481c-aca1-eb670681516b)

10. change default branch to this new version on Github website : [Change Default Branch](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/changing-the-default-branch)




![change_default](https://github.com/user-attachments/assets/172f5448-a73b-4607-8e7d-aef387284838)

11. Update Curaengine in the same way, and change the default branch to latest. 


![cura_engine_upstream_branch](https://github.com/user-attachments/assets/35459ae7-1fe1-4c79-b5c5-2de4a793f958)


![cura_engine_create_branch](https://github.com/user-attachments/assets/b2a2b20d-b3e2-4663-8298-a2e6545862ad)

![name_engine](https://github.com/user-attachments/assets/d6624033-48b3-4d44-b87b-02c21ee842c4)

![engine_publish_branch](https://github.com/user-attachments/assets/9882e7ce-c1b0-4145-add9-7ffad682ae49)

![alt text](docs/engine_merge.png)
![engine_merge](https://github.com/user-attachments/assets/85422df7-8c13-4354-8591-ba2f3203cbeb)

![alt text](docs/previous_engine.png)
![previous_engine](https://github.com/user-attachments/assets/54c61858-4122-43e2-83b9-8592195ca993)


![alt text](docs/default_engine.png)
![default_engine](https://github.com/user-attachments/assets/199feda5-e7fc-4e6c-a89e-537ea88ca4be)

12. Follow instruction in Installation/Compilation to compile Fracktory and CuraEngine again. The Build environment may need to be updated since the last update, so update as needed by referenceing [Running Cura From Source](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source)

13. Github Actions may need to be updated to properly work. refer [Cura Windows Installer Workflow](https://github.com/Ultimaker/cura-workflows/blob/main/.github/workflows/cura-installer-windows.yml) and edit `\Fracktory-5\.github\workflows\cura-installer-windows.yml` accordingly.