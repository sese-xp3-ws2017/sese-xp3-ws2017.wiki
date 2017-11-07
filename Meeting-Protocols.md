# Meeting Protocols

Summary of all meetings and decicions.

## Meeting 2017.11.07

over TS: @lkerck, @querqueq, @Alwaysgone, @a-kraschitzer and @Laszlo32

* kill dev branch
* @johannes write down coding workflow (summarize/restructure codestyle.md, contrib.md & devops.md)
    * Test driven development
    * Branch and merge workflow
    * Pair programming workflow
      1. Analyse together
      2. Define interfaces
      3. Dev A writes tests
      4. Dev B writes implementation
    * Hot potatoe workflow
      1. Assign task to 2 devs
      2. First come first serve writes the tests
      3. Other dev has to implement
      4. Third devs reviews
* Logger initialisation in class with @Log
* Suffix for jpa objects: "Entity"
* templating engine example till tomorrow midday
* move all non preliminary tasks from sprint 1 to sprint 2 (done)
* use entities as dto
* move repository to different namespace
* use label to classify ticket difficulty
* feature branch name scheme: "f_#{nr}_{description}" nr= ticket nummer, description= free description of feature
* documentation changes in branches: "d_{description}"
* write issue # in commit message
* commit as often as possible
* commit and push when you stop working
* add templates for issues and pull request
* change merge requests to pull requests in the documentation