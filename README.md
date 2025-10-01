# git-workshop
1083280 amin
## Het programma
Introductie git:
1. Hoe maak je een nieuwe branch (command line & pycharm)
2. Hoe stage je changes (command line & pycharm)
3. Hoe maak je een commit (command line & pycharm)
4. Hoe push je een commit (command line & pycharm)
5. Hoe los je een merge conflict op
   - Hoe merge je changes uit main naar jouw branch (command line & pycharm)

## Opdracht
- Maak een eigen branch met naam `<studentnummer>-readme-toevoeging`
- Maak een commit in die branch waarin je je Studentnummer en naam toevoegt in de readme
- Push deze naar github en maak een merge request
- Wacht op je beurt.
- Los je merge conflict op
- Merge je merge request naar main

## instructie merge conflict oplossen
- Switch naar main
- pull
- switch naar je eigen branch
- merge main naar jouw branch
- los de merge conflict op
- commit
- push
- merge pull request naar main

## Aanwezigen

0846165-Sietze
1116608 - ana

## Commando cheat sheet
### Huidige status in git (wat ga ik committen / in welke branch zit ik)
git status

### commit met message
git commit -m "commit message"

### Lijst van alle branches
git branch

### Branch aanmaken
git branch <branchnaam>

### Wisselen van branch
git switch <branchnaam>

### Maken en wisselen van branch
git switch -C <branchnaam>

### Pushen van een branch
git push