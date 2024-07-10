# Overview
# Steps
## Setup steps on `Ubuntu`
- Assuming the project folder is called `theProject`.
```
sudo apt update
sudo apt install -y python3 python3-pip
sudo apt install -y python3-venv

# Chrome for WebDrive
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install ./google-chrome-stable_current_amd64.deb

cd jc-all/theProject
python3 -m venv venv
source venv/bin/activate

# Ubuntu dev packages
sudo apt install -y build-essential
sudo apt install -y python3-dev
sudo apt install -y libffi-dev
sudo apt install -y libssl-dev
sudo apt install -y zlib1g-dev
sudo apt install -y libbz2-dev
sudo apt install -y libreadline-dev
sudo apt install -y wget
sudo apt install -y curl
sudo apt install -y llvm
sudo apt install -y libncurses5-dev
sudo apt install -y libncursesw5-dev
sudo apt install -y xz-utils
sudo apt install -y tk-dev
sudo apt install -y liblzma-dev
sudo apt install -y python3-venv

pip install --upgrade pip setuptools wheel # in (venv)
pip install pymongo selenium webdriver-manager django 
```

### Notes
- Got error output in output from `pip_install_requirements`
  ```
  (venv) ubuntu@ip-172-31-46-157:~/jc-all/theProject$ pip install -r ../gh/jcbackend/app/requirements.txt 
  ```
  Solution is to just do:
  ```
  pip install pymongo selenium webdriver-manager django
  ```
- Some packages got error installing.
- Tried random packages, most succeeded.
- `venv` is a must on AWS instance to run Django.