# Linux OS

1- Download the .tar.gz [**click here**](https://github.com/MsMatias/MixturePy/releases/download/v0.0-beta.7/MixturePy-0.7.0.linux-x86_64.tar.gz)

2- Execute the following command into the folder where it was downloaded MixturePy-0.7.0.linux-x86_64.tar.gz

`sudo tar -zxvf MixturePy-0.7.0.linux-x86_64.tar.gz`

3- After executing the command, a folder called **usr** will be created.

`cd usr/bin`

4- Execute 

`./server`

4- It will automatically open a new tab in web browser with dash application. If it not happened enter the follow url 127.0.0.1:8082

# Windows OS
1- Download **MixturePy-0.7.0-amd64.msi** [**click here**](https://github.com/MsMatias/MixturePy/releases/download/v0.0-beta.7/MixturePy-0.7.0-amd64.msi)

2- Run this file

3- Select folder to install

4- After to finish the install enter to the folder when installed MixturePy

5- Run MixturePy.exe

6- It will automatically open a new tab in web browser with dash application. If it not happened enter the follow url 127.0.0.1:8082

# Running DashApp on repository
If you want run DashApp interface without install release, you can cloning the repository and change branch to **dash-app**

1- Verify that you have the follow dependencies:
 - waitress
 - dash
 - dash-renderer
 - dash-html-components
 - dash-core-components
 - plotly

If in the case not exist the dependecis run:
`pip3 install dash`
`pip3 install dash-renderer`
`pip3 install dash-html-components`
`pip3 install dash-core-components`
`pip3 install plotly`
`pip3 install waitress`

1- `cd app`

2- run command `python3 server.py`

3- It will automatically open a new tab in web browser with dash application. If it not happened enter the follow url 127.0.0.1:8082

## Next step: Running [Click Here](https://github.com/MsMatias/MixturePy/wiki/Running-DashApp)