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