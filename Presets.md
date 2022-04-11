1. Install Python3.10 (for other versions it may not work correctly). For MacOS you can use Homebrew: `brew install python@3.10`
2. Create folder <my_folder> on your local machine and download project from github:

`mkdir <my_folder>`

`cd <my_folder>`

`git clone https://github.com/SabinaM9/qa.git`

3. Open PyCharm and open the project by path `/Users/~/<my_folder>/qa`
4. Choose Interpreter:

- open PyCharm -> Preferences... -> Project:qa -> Python Interpreter -> 
<img width="900" alt="image" src="https://user-images.githubusercontent.com/71548098/162770205-b33e8cae-1c21-455e-9bcf-f80983e65786.png">
 -> Add...

- choose `Virtual Environment` -> New environment - path to your venv folder; Base interpreter - path to python3
- click OK -> OK
![EBwaNetEz84](https://user-images.githubusercontent.com/71548098/162758309-c816cd5d-1a9b-4c31-a083-e4257ed58289.jpeg)

5. Wait for indexing
6. Go to working directory by `cd TRT_microservice`
7. Check if venv is active in your terminal, you can activate it on MacOS by: `source .\venv\activate`
8. Install requirements by command: `pip install -r requirements.txt`
