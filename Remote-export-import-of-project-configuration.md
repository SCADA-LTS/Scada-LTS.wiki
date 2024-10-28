## Use 'Import/Data' feature - Incremental data import - recommended

1. Login as admin, then created file cookies: 

`curl -d "username=admin&password=admin&submit=Login" -c cookies http://localhost:8080/Scada-LTS/login.htm`

2. Invoke import, use file cookies, and data_json_encoded:

`curl 'http://localhost:8080/Scada-LTS/dwr/call/plaincall/EmportDwr.importData.dwr' -X POST -b cookies --data-raw $'callCount=1\npage=/Scada-LTS/import_project.htm\nhttpSessionId=\nscriptSessionId=D15BC242A0E69D4251D5585A07806324697\nc0-scriptName=EmportDwr\nc0-methodName=importData\nc0-id=0\nc0-param0=string:`**data_json_encoded**`\nbatchId=8\n'`

## Use 'Import Project' feature - Importing a full project - not recommended
It is important here to generate a cookie file that will be used in requests, and upload a configuration file that we want to import:
1. Login as admin: 

`curl -d "username=admin&password=admin&submit=Login" -c cookies http://localhost:8080/Scada-LTS/login.htm`

2. Upload file: (you have to replace **path_to_project_zip**, the @ character stays)

`curl **-b cookies**  -v **-F importFile=@path_to_project_zip** http://localhost:8080/Scada-LTS/import_project.htm`
If ok:

![Screenshot 2023-01-24 at 10 15 07](https://user-images.githubusercontent.com/35842300/214253167-9991f4c2-33fe-4429-87a8-f3383bb61f64.png)

if not ok:

![Screenshot 2023-01-24 at 10 17 13](https://user-images.githubusercontent.com/35842300/214253528-41150072-52ae-4da2-916d-b8e0a6b8fd1f.png)

3. Import Project: 

`curl 'http://localhost:8080/Scada-LTS/dwr/call/plaincall/EmportDwr.loadProject.dwr' -X POST **-b cookies** --data-raw $'callCount=1\npage=/Scada-LTS/import_project.htm\nhttpSessionId=\nscriptSessionId=D15BC242A0E69D4251D5585A07806324697\nc0-scriptName=EmportDwr\nc0-methodName=loadProject\nc0-id=0\nbatchId=5\n'`

Be careful because the import delete all data from the database, and insert new data: 
- Therefore, if you send a request from step 3, the operation cannot be interrupted then.
- You also cannot do step 3 without doing step 2 within the same session.
- If you break something in the database, following these steps correctly gives you the opportunity to fix it.
Another way is to delete the entire database and create a new one, then the Application will reinitialize the structures in the database, but this will only restore the default structures and allow you to log in to the application as admin;

## Export by REST API:
1. Login: 

`curl -d "username=admin&password=admin&submit=Login" **-c cookies** http://localhost:8080/Scada-LTS/login.htm`

2. Export: 

`curl -L **-b cookies** --output project.zip http://localhost:8080/Scada-LTS/api/export/config/with-images/`
