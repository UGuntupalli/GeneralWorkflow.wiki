A virtual environment is a networked application that allows a user to interact with both the computing environment and the work of other users. Email, chat, web-based document sharing applications are all examples of virtual environments. Simply put, it is a networked common operating space. It is good practice to setup a virtual environment for each project to keep things isolated and avoiding spill-overs and unnecessary overhead. So, it is very helpful to get familiar with the process of setting up a virtual environment. While there are a lot of different virtual environment managers that are available and they have different requirements and processes, to keeps things uniform, straightforward and simple, a unified approach would be helpful. This is a very helpful [resource](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) for common questions regarding Virtual Environments using Anaconda. 

# Setting Up A New Virtual Environment From Scratch
## Using Anaconda Prompt
Anaconda Prompt is a command line editor which runs using `cmd.exe` is the command line interface to Anaconda. Anaconda comes pre-loaded with an environment called `base`. This environment contains some of the most used python packages in it. Following are a few helpful steps: 
1. Create a new environment called `demo` 

> `conda create --name demo` 

> ![Anaconda_Prompt_New_Virtual_Environment](https://user-images.githubusercontent.com/47903157/98604669-579e4000-22a1-11eb-9ad5-be10e22ebd72.PNG)

2. At this point, besides the default `base` environment, we have also created a new virtual environment called `demo`. To get a list of all the environments, we can do the following. 

> `conda info --envs`

> ![List_Of_Conda_Virtual_Environments](https://user-images.githubusercontent.com/47903157/98623395-cfcc2c00-22c8-11eb-9012-96304a8cfbbf.png)

3. As you will notice, the current active virtual environment is the default `base` environment. In order to activate a virtual environment, the following command could be used. You will notice upon the execution of the command, that the command prompt now has been set to `demo` which means that the environment has been activated

> `conda activate demo` 

> ![Activate_Virtual_Environment](https://user-images.githubusercontent.com/47903157/98624333-ccd23b00-22ca-11eb-9a1c-511d7558573d.png)

4. When an environment is activated, we could check the packages that are already installed in the environment

>`conda list` 

> ![List_Of_Packages_Installed](https://user-images.githubusercontent.com/47903157/98763912-eb523800-2397-11eb-8c04-8a7979706eba.png)

  As expected, this environment does not have any packages installed. Let us install a few packages and then try the same command again 

> `conda install pip` 

> `conda list` 

> ![Pip_Install](https://user-images.githubusercontent.com/47903157/98765047-687eac80-239a-11eb-9a9b-fa9cb2716265.png)

> ![Pip_Install_Conda_List](https://user-images.githubusercontent.com/47903157/98765302-18ecb080-239b-11eb-8693-3795bdddee9e.png)


## Using Anaconda Navigator 
1. Create a new environment called `demo` 

> ![New_Environment_Navigator](https://user-images.githubusercontent.com/47903157/98896274-d47a1700-2465-11eb-858e-b1106d37c689.png)

2. Install a new package in the virtual environment 

> ![Install_New_Package_Anaconda_Navigator](https://user-images.githubusercontent.com/47903157/98895989-400fb480-2465-11eb-9630-233979160bbb.png)

> ![Install_Pip_Anaconda_Navigator](https://user-images.githubusercontent.com/47903157/98894820-e3ab9580-2462-11eb-9ba1-c2e6fd8efa62.PNG)


# Setting Up A New Virtual Environment From `environment.yml`
Typically, when using pre-developed packages all the required dependencies will be distributed using an `environment.yml` file. Another popular option
is `requirements.txt`, however typically while using Anaconda `environment.yml` is the commonly used option. The following steps outline how to install 
a virtual environment using both Anaconda Prompt as well as Anaconda Navigator.

## Using Anaconda Prompt
Navigate to the location where the `environment.yml` file exists. Run the following command to install the virtual environment

> `conda env create -f environment.yml` 

> ![Anaconda_Prompt_Environment_yml](https://user-images.githubusercontent.com/47903157/98898547-1e193080-246b-11eb-9f43-430c227c96fb.png)

## Using Anaconda Navigator 

> ![Anaconda_Navigator_Environment_yml](https://user-images.githubusercontent.com/47903157/98899559-02af2500-246d-11eb-9134-08bb25f20dd5.png)