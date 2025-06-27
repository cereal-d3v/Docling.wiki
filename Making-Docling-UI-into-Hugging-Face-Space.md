# How to make a Hugging Face Space

**1. Set up your Hugging Face Space (if you haven't already):**

  * Go to [[Hugging Face Spaces](https://huggingface.co/spaces)](https://huggingface.co/spaces) and click "Create new Space."
  * Give it a name (e.g., `Docling-Ui`), choose an SDK (Gradio, Streamlit, Docker, etc., based on what `docling-serve` is designed for), and set its visibility.

**2. Add your Hugging Face Space as a remote to your `docking-serve` GitHub repository:**

  * **Navigate to your local clone of the `docking-serve` GitHub repository.**

    ```bash
    cd path/to/your/docling-serve-repo
    ```

  * **Add the Hugging Face Space as a new remote.**
    You'll use the URL of your Hugging Face Space, which follows the format `https://huggingface.co/spaces/YOUR_USERNAME/YOUR_SPACE_NAME.git`.

    ```bash
    git remote add space https://huggingface.co/spaces/CerealDev/Docling-Ui.git
    ```

    (Replace `CerealDev/Docling-Ui` with your actual Space URL.)

**3. Push your `docling-serve` repository to the Hugging Face Space:**

  * **Initial Push (Force Push Recommended for First Sync):** For the very first push to an empty or intended-to-be-overwritten Hugging Face Space, it's common to force push to ensure everything syncs correctly and overwrites any placeholder content.

    ```bash
    git push --force space main
    ```

    (Or `master` if your `docking-serve` repo's main branch is `master`).

    You will be prompted for your Hugging Face username and a **Hugging Face access token**.

      * **How to get a Hugging Face Access Token:**
        1.  Go to [[Hugging Face Settings](https://huggingface.co/settings/tokens)](https://huggingface.co/settings/tokens).
        2.  Click "New token."
        3.  Give it a name (e.g., "Docling-Ui-Deploy").
        4.  Set the role to "write" to allow pushing changes.
        5.  Copy the generated token.

**4. Set up GitHub Actions for automatic synchronization (Highly Recommended):**

This is the best way to keep your Hugging Face Space in sync with your GitHub repository. Every time you push to your GitHub repo, the GitHub Action will automatically push those changes to your Hugging Face Space.

  * **Create a GitHub Actions workflow file:** In your `docking-serve` GitHub repository, create a directory `.github/workflows/` if it doesn't exist. Inside it, create a new file (e.g., `sync_to_hf_space.yml`):

    ```yaml
    name: Sync to Hugging Face Hub

    on:
      push:
        branches: [main] # or master, depending on your main branch name
      workflow_dispatch: # Allows manual triggering from GitHub Actions tab

    jobs:
      sync-to-hub:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v3
            with:
              fetch-depth: 0
              lfs: true # Essential if you have large files tracked with Git LFS

          - name: Push to Hugging Face Space
            env:
              HF_TOKEN: ${{ secrets.HF_TOKEN }} # This will be a GitHub Secret
            run: |
              git config --global user.email "action@github.com"
              git config --global user.name "GitHub Action"
              git push https://CerealDev:$HF_TOKEN@huggingface.co/spaces/CerealDev/Docling-Ui.git main # Replace with your actual username and Space name
    ```

  * **Add your Hugging Face Token as a GitHub Secret:**

    1.  Go to your `docling-serve` GitHub repository.
    2.  Click on "Settings" (usually on the right sidebar).
    3.  Go to "Secrets and variables" \> "Actions" \> "Repository secrets."
    4.  Click "New repository secret."
    5.  Name it `HF_TOKEN` (must match the name in the workflow file).
    6.  Paste your Hugging Face access token (the one you generated in step 3) into the "Secret value" field.
    7.  Click "Add secret."

Now, whenever you push changes to the `main` branch of your `docking-serve` GitHub repository, the GitHub Action will automatically push those changes to your Hugging Face Space, and it will handle Git LFS files correctly.

This setup provides a robust and automated way to manage your Hugging Face Space content from your dedicated GitHub repository.


