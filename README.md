Image Generation and GitHub Integration

This notebook demonstrates how to generate images using the Hugging Face Inference API and then push these generated images to a GitHub repository.
Project Overview

The core of this project involves:

    Utilizing the huggingface_hub library to interact with various image generation models (specifically FLUX.1-schnell in this example).
    Generating an image based on a textual prompt.
    Saving the generated image locally.
    Converting the image to a display-compatible format (PNG for Colab display).
    Configuring Git and GitHub credentials within the Colab environment.
    Cloning a GitHub repository.
    Adding the generated image to the cloned repository.
    Committing and pushing the image to GitHub.

Setup and Configuration

To run this notebook successfully, you'll need to configure a few things:
1. Hugging Face Token

A Hugging Face API token is required to use the InferenceClient.

    Obtain a token: Generate a new access token from your Hugging Face settings page.
    Update the code: Replace the placeholder "HF_TOKEN" in the first Python cell with your actual token. Always treat your token as sensitive information.

2. Git User Credentials

Before interacting with Git, you need to set your user name and email globally. This is used in Git commit messages.

    Update the code: In the designated Python cell, replace "YOUR_GITHUB_USERNAME" and "YOUR_GITHUB_EMAIL" with your actual GitHub username and the email associated with your GitHub account.

3. GitHub Personal Access Token (PAT)

To push changes to a GitHub repository from Colab, especially for private repositories, a Personal Access Token (PAT) is the recommended authentication method. Using your password directly is discouraged.

    Generate a PAT:
        Go to your GitHub settings: Settings > Developer settings > Personal access tokens > Tokens (classic).
        Click Generate new token (classic).
        Give it a descriptive name (e.g., colab_repo_access).
        Set an expiration date (or choose no expiration for convenience, but be mindful of security).
        Grant it the repo scope (this allows full control of private repositories).
        Click Generate token.
        Copy the token immediately! You won't be able to see it again.
    Store as Colab Secret:
        In Google Colab, click the 🔑 icon on the left sidebar (Secrets).
        Add a new secret.
        Name it GITHUB_TOKEN.
        Paste your copied PAT into the Value field.
        Ensure Notebook access is toggled ON for this secret.

4. GitHub Repository Details

You need to specify the owner and name of the GitHub repository you wish to push to.

    Update the code: In the Python cell for cloning the repository, replace "YOUR_GITHUB_USERNAME" and "YOUR_REPO_NAME" with the owner's username (or your own if it's your repo) and the exact name of the repository. For example, if your repository URL is https://github.com/zombievivek/image_generation, then repo_owner = "zombievivek" and repo_name = "image_generation".

How to Use

    Generate Image: Run the first Python cell to generate an image based on the prompt and save it as ai_agent_diagram.webp.
    Display Image: Run the next Python cell to convert the WebP image to PNG and display it directly in Colab's output.
    Configure Git: Run the cell to set your Git username and email.
    Clone Repository: Run the cell to clone your specified GitHub repository. Ensure your GITHUB_TOKEN secret is set up correctly.
    Move and Push: Run the final sequence of cells to move the generated image into your cloned repository, commit the changes, and push them to your GitHub remote (main branch by default).

Output

Upon successful execution, you will find ai_agent_diagram.png added to the root of your specified GitHub repository.
License

This project is open-source and available under the MIT License.
