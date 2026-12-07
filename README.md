## Ex.No.6 Development of Python Code Compatible with Multiple AI Tools

Aim: 

Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools.

Explanation:

Develop a python code that integrates multiple AI tool by interacting with their APIs.
Compare outputs from different APIs.
Analyze the response and the Output.

The aim is to understand how to request help from AI tools for tasks like writing Python code, integrating with APIs, comparing outputs, and generating actionable insights.
Import the required Python libraries such as requests, os, and json.

Algorithm
Obtain API keys for different AI platforms such as OpenAI, Gemini, and Claude.
Define a common input prompt for all AI tools.
Create separate functions to send requests to each AI platform using its API.
Receive and extract the generated responses.
Store the responses for comparison.
Compare the outputs based on accuracy, clarity, relevance, and completeness.
Identify similarities and differences between the responses.
Generate actionable insights based on the comparison.
Display the final results in a structured format.

Python Code
import os
from openai import OpenAI
from google import genai

# Initialize AI clients using API keys
openai_client = OpenAI(
    api_key=os.getenv("OPENAI_API_KEY")
)

gemini_client = genai.Client(
    api_key=os.getenv("GEMINI_API_KEY")
)

# Common prompt
prompt = """
Explain the basics of Blockchain Technology
in simple language for undergraduate students.
Include definition, working, advantages and applications.
"""

# Function to get OpenAI response
def get_openai_response(prompt):
    try:
        response = openai_client.responses.create(
            model="gpt-5",
            input=prompt
        )
        return response.output_text
    except Exception as e:
        return f"OpenAI Error: {e}"

# Function to get Gemini response
def get_gemini_response(prompt):
    try:
        response = gemini_client.models.generate_content(
            model="gemini-2.5-flash",
            contents=prompt
        )
        return response.text
    except Exception as e:
        return f"Gemini Error: {e}"

# Generate responses
openai_output = get_openai_response(prompt)
gemini_output = get_gemini_response(prompt)

# Display responses
print("\n--- OPENAI OUTPUT ---")
print(openai_output)

print("\n--- GEMINI OUTPUT ---")
print(gemini_output)

# Compare outputs
def compare_outputs(output1, output2):
    if output1.startswith("OpenAI Error") or \
       output2.startswith("Gemini Error"):
        return "Comparison incomplete due to an API error."

    words1 = set(output1.lower().split())
    words2 = set(output2.lower().split())

    common_words = words1.intersection(words2)
    total_words = words1.union(words2)

    similarity = (
        len(common_words) / len(total_words) * 100
        if total_words else 0
    )

    print("\n--- OUTPUT COMPARISON ---")
    print(f"Common vocabulary similarity: {similarity:.2f}%")

    return similarity

similarity = compare_outputs(
    openai_output,
    gemini_output
)

# Generate actionable insights
print("\n--- ACTIONABLE INSIGHTS ---")

if isinstance(similarity, (int, float)):
    print("1. Review both responses for factual accuracy.")
    print("2. Identify important points present in both outputs.")
    print("3. Check differences and verify them using reliable sources.")
    print("4. Select the clearest and most complete explanation.")
    print("5. Improve the prompt if either response lacks details.")
else:
    print(similarity)
Result: 
Python code was successfully developed to integrate multiple AI tools through their APIs. The program sends a common prompt to OpenAI and Google Gemini, collects their responses, compares the generated outputs, and produces actionable insights. Thus, the experiment demonstrates how multiple AI tools can be integrated using Python to automate tasks, analyze responses, and support better decision-making.
