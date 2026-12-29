# Secret-Message-Decoder
C# console application that extracts character coordinates from HTML and reconstructs a hidden message.
Retrieves structured information from a published Google Docs document and reconstructs a hidden message using character coordinates.

# Overview
The application downloads a published HTML document, extract character information and their corresponding x and y coordinates, and reconstructs a two-dimensional grid to reveal the hidden message

# Technologies used
C#

.Net

HtmlAgilityPack

HTTP Client

XPath

Dictionaries and nested loops

# How it works
Retrieves the published Google Docs document using an HTTP GET request.

Parses the HTML using HtmlAgilityPack.

Extracts the x-coordinate, character and y-coordinate from each table row.

Stores characters in a dictionary using coordinate pairs.

Tracks the maximum x and y coordinates.

Reconstructs the grid and prints the hidden message.

# How to run
Clone the repository.

Open the project in Visual Studio or VS Code.

Restore the NuGet packages.

Run the application using:

dotnet run

# Concepts Demonstrated
HTTP communication

HTML parsing

Data extraction

Dictionary-based data storage

Coordinate mapping

Nested iteration

Input validation




