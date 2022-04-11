1. Install Python3 - https://realpython.com/installing-python/
2. Create folder <my_folder> on your local machine and download project from github:

`mkdir <my_folder>`

`cd <my_folder>`

`git clone https://github.com/SabinaM9/qa.git`

5. Open PyCharm and open the project by path `/Users/~/<my_folder>/qa`
1. Choose Interpreter:

- open PyCharm -> Preferences... -> Project:qa -> Python Interpreter -> 
<img width="37" alt="image" src="https://user-images.githubusercontent.com/71548098/162757208-c29da704-8be0-4c34-a85d-ee9ac22f5fc8.png">
 -> Add...

- choose `Virtual Environment` -> New environment - path to your venv folder; Base interpreter - path to python3
![EBwaNetEz84](https://user-images.githubusercontent.com/71548098/162758309-c816cd5d-1a9b-4c31-a083-e4257ed58289.jpeg)








install venv:

`mkdir <my_folder>`

`cd <my_folder>`

`python3 -m venv venv`

3. Activate venv:
`source .\venv\activate`
4. Copy project from github into <my_folder>:
`git clone https://github.com/SabinaM9/qa.git`
5. Open PyCharm and open the project
6. Install requirements by command: `pip install requirements.txt`

