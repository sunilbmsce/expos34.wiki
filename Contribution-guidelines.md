Please follow the guidelines provided here to contribute new features to Financial Reporting applications. 

## Setting up a development environment 

> ### Step 1 : Run below command to Clone repo
> ```git clone https://github.com/sunilbmsce/expos34```

> ### Step 2 : Run below command for Conda setup 
> ```conda create environment.yml```
> ```conda activate report_dev```
> ```conda install requirnments.txt```

> ### Step 3 : Create development branch 
> ```git checkout -b branch_name```

> ### Step 4 : Run test cases 
> ```py.test --cov-config setup.cfg```

## Git branching and release process
Three way git branching strategy is followed to increase collaboration while maintaining stable code releases. 
1. Master : This branch will have the latest code
2. Release : This branch will have the code to be released
3. Develop : This branch will have the new feature code under development 

![image](https://user-images.githubusercontent.com/9046487/177457172-68015652-1fc6-4601-bcf0-b0fbd98184f5.png)

[Source : McKenzie Cameron]

As shown in the image we will pull the development code into the release branch after testing and then pull the code into the master branch after the release.

## Development and Release Check list  
- [ ] Follow coding principles
- [ ] Run unit test 
- [ ] Pass all integration testing
- [ ] Perform pylint and address formatting issues 
- [ ] Update documentation to reflect the new features
- [ ] Provide Business approval for user testing 
