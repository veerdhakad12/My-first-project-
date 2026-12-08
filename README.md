# My-first-project-
LLM related projects 

import requests

# Import the Requests library
url = "https://pokeapi.co/api/v2/pokemon/charizard"

# Send a GET request
response = requests.get(url, timeout=10)

# Check the status code
if response.status_code == 200:

    # Convert JSON response into Python dictionary
    data = response.json()

    # Extract and display relevant information
    print("Name:", data["name"])
    print("Height:", data["height"])
    print("Weight:", data["weight"])

else:
    print("Error:", response.status_code)
    
