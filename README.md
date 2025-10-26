# AI Interview Coach using LangGraph

This project implements an intelligent interview coaching system using LangGraph and OpenAI's GPT-4. The system helps users prepare for job interviews by simulating realistic interview scenarios with contextual awareness of the company, position, and interviewer.

## Features

- 🔍 **Automated Company Research**: Gathers and analyzes information about the target company
- 👤 **Interviewer Profile Analysis**: Researches the interviewer's background when available
- ❓ **Dynamic Question Generation**: Creates relevant interview questions based on:
  - Company context
  - Job position requirements
  - User's background
  - Interviewer's profile
- 🤖 **Interactive Interview Simulation**: Conducts a realistic interview session with:
  - Contextual questions
  - Real-time feedback
  - Actionable improvement suggestions

## Prerequisites

- Python 3.x
- OpenAI API key
- Required Python packages:
  - langchain-community
  - langchain-openai
  - langgraph
  - openai

## Setup

1. Clone this repository
2. Set up your environment variables:
   ```bash
   export OPENAI_API_KEY='your-api-key-here'
   ```
3. Install the required packages:
   ```bash
   pip install langchain-community langchain-openai langgraph
   ```

## Configuration

The notebook allows you to configure:

- `COMPANY`: Target company name
- `LOCATION`: Company location (ISO country code)
- `POSITION`: Job position you're interviewing for
- `BACKGROUND`: List of your background experiences
- `INTERVIEWER`: Name of the interviewer (works best with high-profile individuals)

## How It Works

The system uses a LangGraph workflow with the following steps:

1. **Company Research**: Gathers information about the target company
2. **Interviewer Research**: Collects information about the interviewer
3. **Question Generation**: Creates tailored interview questions
4. **Interactive Interview**: Conducts the interview with real-time feedback
5. **User Interaction**: Allows users to provide answers and receive feedback

## Usage

1. Open `main.ipynb` in Jupyter Notebook or VS Code
2. Configure the variables with your specific details
3. Run all cells in order
4. Participate in the interactive interview session
5. Type "quit", "exit", "stop", or "end" to finish the practice session

## Workflow Visualization

The project includes a visual representation of the workflow using Mermaid diagrams, showing the complete interview preparation and execution process.

## Technical Details

The project leverages several advanced technologies:

- **LangGraph**: For creating a structured workflow
- **OpenAI GPT-4**: For natural language processing and generation
- **Langchain**: For chaining together language model operations
- **IPython**: For interactive notebook interface

## Contributing

Feel free to open issues or submit pull requests with improvements to the system.

## License

This project is open-source and available under the MIT License.
