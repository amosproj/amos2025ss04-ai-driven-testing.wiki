## Create a release candidate:
First make sure that the status is working. 

1. Go to: https://github.com/amosproj/amos2025ss04-ai-driven-testing/releases
2. Draft a new release 
3. Make sure target is **development**
4. Choose a tag &rarr; Create new tag: **sprint-XX-release-candidate**\
![grafik](https://github.com/user-attachments/assets/5b021eba-37ea-4590-a344-61e26ab023bb)
5. Generate release notes
6. Set **Set as a pre-release**
7. Unset **Set as the latest release**
8. Publish release

## Create the Pull Request from Dev to Main

1. Go to: https://github.com/amosproj/amos2025ss04-ai-driven-testing/compare
2. Set **main** as base and **development** as compare
3. Create pull request named prepare sprint-XX-release or something

## Release the release candidate:

1. When decided to release (by PO or Devs, TBD): Merge pull request into **main**
1. Go to: https://github.com/amosproj/amos2025ss04-ai-driven-testing/releases
2. Draft a new release
3. Make sure target is **main**
4. Choose a tag &rarr; Create new tag: **sprint-XX-release**\
![grafik](https://github.com/user-attachments/assets/c32403f3-7aa0-4ba8-b8a6-4eecaf521616)
5. Generate release notes
6. Set **Set as the latest release**
7. Publish release


### Alternative way to create a tag

0. ```git checkout main```
1. ```git pull origin main```
2. ```git tag sprint-XX-release```
3. ```git push origin --tags```