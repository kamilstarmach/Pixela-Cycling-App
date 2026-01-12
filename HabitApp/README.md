# Pixela Cycling Tracker 🚴‍♂️

A simple Python script for tracking daily cycling distance using the **Pixela** service (https://pixe.la).

This project allows you to:
- create a Pixela user
- create a graph
- add a daily pixel (entry)
- update an existing pixel
- delete a pixel

---

## Requirements

- Python 3.7+
- Pixela account
- `requests` library

Install dependencies:
```bash
pip install requests
Configuration
Fill in the following variables in the Python file:

python
Skopiuj kod
USERNAME = "YOUR USERNAME"
TOKEN = "YOUR SELF GENERATED TOKEN"
GRAPH_ID = "YOUR GRAPH ID"
Variable description
USERNAME – your Pixela username

TOKEN – your Pixela API token (keep it secret!)

GRAPH_ID – unique graph ID (e.g. cycling1)

Create a User (run once)
Uncomment the following code and run the script once:

python
Skopiuj kod
response = requests.post(url=pixela_endpoint, json=user_params)
print(response.text)
Create a Graph (run once)
Uncomment:

python
Skopiuj kod
response = requests.post(
    url=graph_endpoint,
    json=graph_config,
    headers=headers
)
print(response.text)
Graph configuration:

unit: kilometers (Km)

type: float

color: ajisai

Add a Daily Entry
When you run the script, you will be asked:

sql
Skopiuj kod
How many kilometers did you cycle today?
The entry will be created automatically for today’s date.

python
Skopiuj kod
response = requests.post(
    url=pixel_creation_endpoint,
    json=pixel_data,
    headers=headers
)
print(response.text)
Update an Entry
To update today’s cycling distance, uncomment:

python
Skopiuj kod
response = requests.put(
    url=update_endpoint,
    json=new_pixel_data,
    headers=headers
)
print(response.text)
Delete an Entry
To delete today’s entry, uncomment:

python
Skopiuj kod
response = requests.delete(
    url=delete_endpoint,
    headers=headers
)
print(response.text)
Date Format
Pixela requires the following date format:

nginx
Skopiuj kod
YYYYMMDD
Used in the code as:

python
Skopiuj kod
today.strftime("%Y%m%d")
Security Notes
⚠️ Do not commit your API token to a public repository
It is recommended to use environment variables instead:

bash
Skopiuj kod
export PIXELA_TOKEN="your_token"
Graph Preview
After setup, your graph will be available at:

bash
Skopiuj kod
https://pixe.la/v1/users/<USERNAME>/graphs/<GRAPH_ID>.html
Author
Educational project – Python + REST API (Pixela)

Happy coding and safe rides 🚴‍♀️