# Modifying and Adding Commands to SimpleSearchAI

Welcome to the guide on how to modify and add commands to the **SimpleSearchAI** project. This page provides step-by-step instructions for making changes and expanding the functionality of the AI chatbot.

## Understanding Commands and AI Behaviors

In the context of the **SimpleSearchAI** project, a **command** is a specific instruction that you can give to the AI chatbot. When you provide a command, the AI interprets it and responds with a corresponding behavior. Behaviors are predefined actions that the AI takes based on the command it receives.

For example, if you instruct the AI to perform a search, the AI will understand the search command, retrieve information from the internet, and provide you with summarized search results. Similarly, you can enable Text-to-Speech (TTS) by using a specific command, and the AI will respond by converting its text responses into spoken words.

## Table of Contents

- [Getting Started](#getting-started)
- [Modifying Responses](#modifying-responses)
- [Adding New Commands](#adding-new-commands)

## Getting Started

Before you begin, make sure you have the necessary tools and environment set up:

1. **Python**: Ensure you have Python installed on your system.
2. **PoeAI Token**: Replace `YOUR_POE_TOKEN` in the code with your actual Poe API token.
3. **Required Libraries**: Install the required libraries using `pip install poe bs4 pyttsx3`.

## Modifying Responses

You can modify the AI's responses to customize its behavior:

1. Open the `SimpleSearchAI` code in your preferred code editor.
2. Locate the `start_chat()` function.
3. Within the loop, you'll find AI responses like `ai_response = get_poe_response(...)`.
4. Modify the text within the `get_poe_response(...)` function call to change the AI's responses.
5. Save the changes and run the script to test your modifications.

## Adding New Commands

You can extend the functionality of the AI by adding new commands:

1. Open the `SimpleSearchAI` code in your code editor.
2. Locate the `start_chat()` function.
3. Inside the loop, you can add new `if` conditions to check for user input.
4. Define the behavior of the new command within the appropriate `if` block.
5. Test the new command by running the script and interacting with the AI.

## Example: Adding a New Search Command

To add a new search command:

1. Add a new `if` condition to handle the user input, such as:
   ```python
   if user_input.lower().startswith("<search: "):
       search_term = user_input[9:-1]
       search_results = search_duckduckgo(search_term)
       # Process and respond to search results
Implement the search_duckduckgo(...) function to retrieve search results.
Process the search results and craft a response to provide to the user.
Remember to test your modifications thoroughly to ensure the AI responds correctly to new commands and modified responses.

This guide provides a basic overview of how to modify and extend the capabilities of the SimpleSearchAI project. Experiment with different changes and additions to create a more personalized and powerful AI chatbot.

For questions, feedback, or assistance, feel free to [contact us](mailto:mmkkaaii@outlook.com).


This version of the guide emphasizes how commands lead to specific behaviors performed by the AI chatbot, and it provides examples of how users can instruct the AI to carry out various tasks.
