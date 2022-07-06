## Setting up a development environment 

> ### Step 1 : Clone repo
> ```git clone https://github.com/sunilbmsce/expos34```

> ### Step 2 : Conda setup 
> ```conda create environment.yml```
> ```conda activate report_dev```
> ```conda install requirnments.txt```

> ### Step 3 : Creating development branch 
> ```git checkout -b branch_name```

> ### Step 4 : Running test
> ```py.test --cov-config setup.cfg```

## Git branching and release process
![image](https://user-images.githubusercontent.com/9046487/177457172-68015652-1fc6-4601-bcf0-b0fbd98184f5.png)

citation:
  - type: article
  - authors: "McKenzie Cameron"
  - Article link: "https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Gitflow-release-branch-process-start-finish"

## Coding standards
-- Expand
Please follow the coding standards from [pep 8](https://peps.python.org/pep-0008/). 

## Check list  
- [ ] Follow coding principles
- [ ] At least 90% unit test coverage
- [ ] Pass all integration testing
- [ ] Perform pylint and address formatting issues 
- [ ] Update documentation to reflect the new features
- [ ] Provide Business approval for user testing 
