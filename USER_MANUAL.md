# User Manual for FaceFusion on Google Colab

This manual provides detailed instructions on how to use the `FaceFusion_on_Colab.ipynb` notebook.

## Getting Started

1.  **Open the Notebook:** Open the `FaceFusion_on_Colab.ipynb` file in Google Colab.
2.  **Select GPU:** Make sure you have a T4 GPU selected. You can do this by going to `Runtime -> Change runtime type` and selecting `T4 GPU` from the `Hardware accelerator` dropdown menu.

## Step-by-Step Instructions

### 1. Check GPU and Setup Environment

- **Run the first code cell:** This cell will display the GPU information to confirm that you have a T4 GPU allocated.
- **Run the second code cell:** This cell will install FaceFusion and all its necessary dependencies. This might take a few minutes.

### 2. Mount Google Drive

- **Run the third code cell:** This will prompt you to authorize Google Colab to access your Google Drive. Follow the on-screen instructions to mount your drive. This is necessary to save the output video.

### 3. Select Source Image and Target Video

- **Run the fourth code cell:** This cell provides an interface to upload your source image and target video.
    - When prompted, click the "Choose Files" button to upload your source image.
    - After the source image is uploaded, you will be prompted to upload your target video.
- **File Paths:** The paths to the uploaded files will be stored and displayed for you to verify.

### 4. Run FaceFusion

- **Run the fifth code cell:** This is the main processing step. It will run FaceFusion with the source image and target video you provided.
    - The output video will be saved to a folder named `FaceFusion_Output` in your Google Drive.
    - The progress of the face swapping process will be displayed in the cell's output.

### 5. Access the Output

- Once the process is complete, you can find the output video in the `FaceFusion_Output` folder in your Google Drive.

## Troubleshooting

- **"No GPU found" error:** Make sure you have selected the T4 GPU in the runtime settings.
- **File not found error:** Ensure that you have uploaded both the source image and the target video successfully.
- **Google Drive authentication issues:** Try re-running the Google Drive mounting cell and follow the authentication steps carefully.
