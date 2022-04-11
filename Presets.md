1. Install Python3.10. For MacOS you can use Homebrew: `brew install python@3.10`
2. Create folder <my_folder> on your local machine and download project from github:

`mkdir <my_folder>`

`cd <my_folder>`

`git clone https://github.com/SabinaM9/qa.git`

3. Open PyCharm and open the project by path `/Users/~/<my_folder>/qa`
4. Choose Interpreter:

- open PyCharm -> Preferences... -> Project:qa -> Python Interpreter -> Add...

- choose `Virtual Environment` -> New environment - path to your venv folder; Base interpreter - path to python3.10
- click OK -> OK
<img width="900" alt="image" src="https://user-images.githubusercontent.com/71548098/162770407-b4d8ee77-57cd-423e-acb5-a6c476aed5ef.png">

5. Wait for indexing
6. Go to working directory by `cd TRT_microservice`
7. Check if venv is active in your terminal, you can activate it on MacOS by: `source ./venv/activate`
8. Install requirements by command: `pip install -r requirements.txt`
9. Make migrations to DB:

`python3 manage.py makemigrations`

`python3 manage.py migrate`