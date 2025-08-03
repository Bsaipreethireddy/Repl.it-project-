import json

# Read the input files (this part is usually provided for you)
with open('data-1.json') as f:
    data1 = json.load(f)

with open('data-2.json') as f:
    data2 = json.load(f)


def convert_data_1(data):
    # IMPLEMENT: Convert data from format 1 to unified format
    # Example: data-1.json has keys like: "id", "sender", "message"
    return {
        "userId": data["id"],
        "userName": data["sender"],
        "message": data["message"]
    }


def convert_data_2(data):
    # IMPLEMENT: Convert data from format 2 to unified format
    # Example: data-2.json has keys like: "user" (with nested "id", "name"), and "text"
    return {
        "userId": data["user"]["id"],
        "userName": data["user"]["name"],
        "message": data["text"]
    }


# Combine results
result = []

for item in data1:
    result.append(convert_data_1(item))

for item in data2:
    result.append(convert_data_2(item))

# Save result to a JSON file
with open('result.json', 'w') as f:
    json.dump(result, f, indent=2)

print("Conversion complete. Check result.json")
