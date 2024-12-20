# Setup Virtual Environment

It's recommended to use a virtual environment to manage dependencies. Follow the steps below to set up a virtual environment:

python -m venv qiskit_env

Activate the Virtual Environment:

    For Linux/macOS:

source qiskit_env/bin/activate

For Windows:

    qiskit_env\Scripts\activate

Install Dependencies

With the virtual environment activated, install the necessary dependencies using pip:

pip install --upgrade pip
pip install -r requirements.txt

Note: Ensure that all dependencies are correctly installed to avoid issues during training and inference.


---

### **7. Usage**

**File Name:** `Usage.md`

```markdown
# Usage

QELM allows you to train using synthetic or real datasets. You can use the Command-Line Interface (CLI) for basic runs or the Graphical User Interface (GUI) for an enhanced experience.

## Training the Model

QELM allows you to train using synthetic or real datasets. Use the command-line interface (CLI) for basic runs or the GUI for an enhanced experience.

### CLI Example:

To train the model using the CLI, run the following command:

```bash
python Qelm2.py --train --epochs 02 --lr 0.05