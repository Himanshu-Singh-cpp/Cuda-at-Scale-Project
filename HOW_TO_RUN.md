## How to Run the Code

### Prerequisites

* Python 3.7 or higher
* VS Code (or any terminal)

### Setup Instructions

1. **Set Up a Virtual Environment:**
   * Open VS Code.
   * Open the terminal.
   * Navigate to your project directory:
     ```bash
     cd path\to\your\project
     ```
   * Create a virtual environment:
     ```bash
     python -m venv venv
     ```
   * Activate the virtual environment:
     * **Windows:**
       ```bash
       .\venv\Scripts\activate
       ```
     * **Mac/Linux:**
       ```bash
       source venv/bin/activate
       ```
     * Note: The virtual environment must be activated each time you open a new terminal session.

2. **Install Required Python Packages:**
   * With the virtual environment activated, install the required packages:
     ```bash
     pip install numpy opencv-python-headless
     ```

3. **Configure VS Code Python Interpreter (Optional):**
   * Open the Command Palette (Ctrl+Shift+P or Cmd+Shift+P).
   * Type "Python: Select Interpreter" and choose the interpreter matching your virtual environment (e.g., Python 3.x.x (venv)).

4. **Prepare Input Files:**
   * Place your input images in the input_images/ folder.
   * Supported formats: TIFF, PNG, JPG, and other OpenCV-compatible formats.

5. **Run the Script:**
   * Ensure your virtual environment is activated.
   * Run the script:
     ```bash
     python main.py
     ```
   * Processed images will be saved in the output_images/ folder.

### Troubleshooting

* **Module not found errors:** Ensure the virtual environment is activated and all packages are installed (pip install numpy opencv-python-headless).
* **No output images generated:** Check that input images exist in the input_images/ folder and are in supported formats.
* **Permission errors:** On Mac/Linux, you may need to use chmod +x on shell scripts or run with appropriate permissions.
* **Python version issues:** Verify you're using Python 3.7+ with python --version.

## Proof of Execution

Below are examples of the script in action:

* **Before execution** - Input and Output folders (example with 3 inputs):
  ![alt text](image.png)

* **During execution** - Running the code:
  ![alt text](image-1.png)

* **After execution** - Results in the Output folder:
  ![alt text](image-2.png)

The script processes multiple input images efficiently.
\"@; Set-Content -Path \"c:\\Users\\shiva\\Desktop\\C++\\CUDA_at_scale_project\\HOW_TO_RUN.md\" -Value 
Remove-Item "c:\Users\shiva\Desktop\C++\CUDA_at_scale_project\HOW_TO_RUN.md"
Get-ChildItem "c:\Users\shiva\Desktop\C++\CUDA_at_scale_project\" -Filter "HOW_TO_RUN*"
@"
## How to Run the Code

### Prerequisites

* Python 3.7 or higher
* VS Code (or any terminal)

### Setup Instructions

1. **Set Up a Virtual Environment:**
   * Open VS Code.
   * Open the terminal.
   * Navigate to your project directory:
     ```bash
     cd path\to\your\project
     ```
   * Create a virtual environment:
     ```bash
     python -m venv venv
     ```
   * Activate the virtual environment:
     * **Windows:**
       ```bash
       .\venv\Scripts\activate
       ```
     * **Mac/Linux:**
       ```bash
       source venv/bin/activate
       ```
     * Note: The virtual environment must be activated each time you open a new terminal session.

2. **Install Required Python Packages:**
   * With the virtual environment activated, install the required packages:
     ```bash
     pip install numpy opencv-python-headless
     ```

3. **Configure VS Code Python Interpreter (Optional):**
   * Open the Command Palette (Ctrl+Shift+P or Cmd+Shift+P).
   * Type "Python: Select Interpreter" and choose the interpreter matching your virtual environment (e.g., Python 3.x.x (venv)).

4. **Prepare Input Files:**
   * Place your input images in the input_images/ folder.
   * Supported formats: TIFF, PNG, JPG, and other OpenCV-compatible formats.

5. **Run the Script:**
   * Ensure your virtual environment is activated.
   * Run the script:
     ```bash
     python main.py
     ```
   * Processed images will be saved in the output_images/ folder.

### Troubleshooting

* **Module not found errors:** Ensure the virtual environment is activated and all packages are installed (pip install numpy opencv-python-headless).
* **No output images generated:** Check that input images exist in the input_images/ folder and are in supported formats.
* **Permission errors:** On Mac/Linux, you may need to use chmod +x on shell scripts or run with appropriate permissions.
* **Python version issues:** Verify you're using Python 3.7+ with python --version.

## Proof of Execution

Below are examples of the script in action:

* **Before execution** - Input and Output folders (example with 3 inputs):
  ![alt text](image.png)

* **During execution** - Running the code:
  ![alt text](image-1.png)

* **After execution** - Results in the Output folder:
  ![alt text](image-2.png)

The script processes multiple input images efficiently.
