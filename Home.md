# Welcome to the Questioner Wiki!

## Overview

Welcome to the official wiki for the **Questioner** project! This application is designed to enhance your experience while interacting with the OpenAI ChatGPT model, facilitating the process of gathering answers related to development projects. Whether you're a developer seeking answers to technical queries or a newcomer looking to better understand your project files, the Questioner aims to provide comprehensive support.

## Purpose

The primary goal of the Questioner is to assist users in deriving insights from their development projects by utilizing ChatGPT's powerful language processing capabilities. Users can ask questions regarding their codebase, project files, or any specific development issue, and the Questioner will efficiently process the files and handle interactions to deliver accurate answers.

## Key Features

- **Dynamic File Analysis**: The Questioner automatically analyzes the file structure of your project, ensuring that relevant information is considered while formulating answers.
- **Meta-Question Construction**: Generate specific, contextual questions for ChatGPT based on user queries and project files.
- **Easy Integration**: Simply run the main script with a few command-line options to start querying and gaining insights.
- **Modular Structure**: The project is designed as a collection of Python scripts, enabling easy maintenance and further extension.

## Getting Started

1. **Installation**: To get started, clone the repository and install the dependencies:

   ```bash
   git clone git@github.com:magicalbob/questioner.git
   cd questioner
   pip install -r requirements.txt
   ```

2. **Setting Up OpenAI API**: Make sure you have access to the OpenAI API and set your API key as an environment variable:

   ```bash
   export OPENAI_API_KEY="your_api_key_here"
   ```

3. **Running the Application**: You can run the application using the following command:

   ```bash
   python3 all-together.py --path /path/to/your/project --question "Your question here"
   ```

## Example Use Cases

- **Documentation Assistance:** "Can you provide a detailed explanation of how `module.py` works?"
- **Code Review Support:** "What potential issues do you see in the `main.py` script?"
- **Feature Development:** "What files should I look at to implement the new feature XYZ?"

## Contributing

We welcome contributions from the community! You can help by reporting issues, sending pull requests, improving the documentation, or suggesting new features. 

## License

This project is licensed under the GNU General Public License - see the [LICENSE](LICENSE) file for details.

## Contact

If you have any questions or feedback, please feel free to open an issue on GitHub or reach out to the project maintainers.