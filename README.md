# JSON vs XML vs Protobuf Serialization Comparison

This project demonstrates and compares the file sizes of data serialized in three different formats: **JSON**, **XML**, and **Protocol Buffers**.

The script creates a sample dataset of employees, serializes it into the three formats, saves the files, and then compares their sizes to highlight the efficiency of Protocol Buffers.

## formats Compared
1. **JSON**: A lightweight data interchange format.
2. **XML**: A markup language representing data in a hierarchical structure.
3. **Protocol Buffers (Protobuf)**: Google's language-neutral, platform-neutral, extensible mechanism for serializing structured data.

## Prerequisites
- **Node.js**: Ensure you have Node.js installed on your machine.

## Installation
1. Clone the repository or navigate to the project directory.
2. Install the required dependencies:
   ```bash
   npm install
   ```

## Usage
Run the main script to generate the files and view the comparison:
```bash
node index.js
```

## Results
After running the script, you will see an output similar to the following:

```text
Fichiers générés avec succès.

RÉSULTATS DE COMPARAISON
Taille JSON  : 132 octets
Taille XML   : 229 octets
Taille Proto : 46 octets

Protobuf est environ 65.15% plus léger que JSON sur cet exemple.
```

## Project Structure
- `index.js`: The main script that handles data creation, serialization, file writing, and size comparison.
- `employee.proto`: The Protocol Buffers schema definition for the employee data.
- `package.json`: Project dependencies and configuration.

