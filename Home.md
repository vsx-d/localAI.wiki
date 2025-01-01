# Run Large Language Models locally in WSL or natively in Linux with Docker 🚀
### Introduction 
This wiki provides step-by-step instructions for setting up and running Large Language Models (LLMs) locally in Windows Subsystem for Linux (WSL) or Linux natively with Docker. This guide is perfect for anyone who wants to host LLaMA, Stable Diffusion, or similar models on their local machine without relying on cloud services.

### Disclaimer⚠️
This tutorial assumes a slight knowledge of **Terminal commands**, **WSL**, **Docker**, and **networking**. While the steps are straightforward, familiarity with these topics will help you troubleshoot any issues that might arise.

However, if you're new to these concepts, don't worry! Just follow the instructions step by step, and you'll be able to set everything up successfully. If any issues come up you can feel free to contact me or you can always revisit the steps to make sure everything is set up correctly.

### Prerequisites
Before you begin, ensure that you meet the following requirements:

* Windows 10 or later..

* An NVIDIA GPU (optional but highly recommended for better performance).
* At least 8 GB of RAM (more is recommended for larger models).  

### Happy building! 🚀
***


## 1. Setting up WSL (Linux users can skip this step) 
* Open terminal and execute the following command to install WSL.  
`wsl --install`   

![399558738-2f718026-730a-4334-bb9a-3de0169d6ca4](https://github.com/user-attachments/assets/396a585b-e963-4d8f-8719-7b00afc6cd87)


 

* Now create username and password (Write down the password somewhere safe).  
* After creating a user open a new session of the terminal and run.  
`wsl`  

![Screenshot 2025-01-01 170352](https://github.com/user-attachments/assets/086679a9-ae8e-411d-a332-0b05ee645328)


* Update and Upgrade packages in ubuntu by running below commands   
`sudo apt update` and `sudo apt upgrade` 

## 2. Downloading and running [Ollama](https://ollama.com/download/linux)   
* Paste this command to download Ollama inside WSL or Linux CLI.  
`curl -fsSL https://ollama.com/install.sh | sh`  

![image](https://github.com/user-attachments/assets/33b89c1c-a800-4b64-90b3-a47020c60af1)
* Run the LLaMA 3.1 model using Ollama, execute the following command in WSL.  
`ollama run llama3.1`  


