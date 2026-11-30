# Build VkChat without installing Gradle locally

1. Create a GitHub repository and upload/push the contents of this project to the repository's `main` branch (keep the `.github/workflows/build.yml` file).
2. Open the repository on GitHub and select **Actions**.
3. Choose **Build VkChat** from the workflow list.
4. Click **Run workflow** and confirm.
5. When the run completes successfully, open the run page and download the artifact named **VkChat-3.0.5-vkru**. It contains `VkChat.jar`.

The workflow installs Java 21 and Gradle 8.14.3 in GitHub's runner and runs `gradle --no-daemon createFatJar`.
