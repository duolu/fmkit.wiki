We created a data browser to view and inspect the collected signals. The functions and usage are shown [here](https://www.youtube.com/watch?v=asxqpF7dH10).

![Data Browser](https://github.com/duolu/fmkit/blob/master/pics/browser.png)

## Usage

Just download [fmbrowser.py](https://github.com/duolu/fmkit/blob/master/code_core/fmbrowser.py) and [fmbrowser.conf](https://github.com/duolu/fmkit/blob/master/code_core/fmbrowser.conf) and run the following.

	$ python3 ./fmbrowser.py

Note that "fmbrowser.py" depends on "fmsignal.py", "fmutils.py", and "pyrotation.py". 

It also requires the place of the datasets and metadata, which is specified by the file "[fmbrowser.conf](https://github.com/duolu/fmkit/blob/master/code_core/fmbrowser.conf)" in the same folder as "fmbrowser.py". It is a JSON file containing a dictionary, where the keys are the parameter names, and the values are the actual parameter values. Currently, the following entries are needed.

* "data_folder" - the directory of the dataset folder, e.g., "../data_word210".
* "meta_folder" - the directory of the metadata, e.g., "../meta".
* "devices" - the supported devices, currently it is a list of two devices, ["leap", "glove"].
* "datasets" - the supported datasets, currently it is a list of available datasets, ["word210_en", "word210_cn", ...].
* "mode" - the dataset mode, either "raw_binary" or "raw_csv"

A typical directory configuration is shown as follows.

* fmkit_workspace/
    * code_core/    ---> Here is the code, including "fmbrowser.py".
    * meta          ---> Here is the metadata, i.e., [this](https://github.com/duolu/fmkit/tree/master/meta) folder.
    * data_word210  ---> Here is the dataset folder, e.g., the "word210" datasets downloaded from [here](https://drive.google.com/drive/folders/1RXj0t8NMYt_Jr5lW-BIeAIxw4aX5VshV?usp=sharing).
        * glove_word210_cn_raw_csv/    ---> Data from writing Chinese (cn) using the glove device in CSV format.
        * glove_word210_cn_raw_binary/ ---> Same data as the previous folder but in NumPy ".npy" binary format.
        * glove_word210_en_raw_csv/    ---> Data from writing English (en) using the glove device.
        * leap_word210_en_raw_csv/     ---> Data from writing English (en) using the Leap Motion device.

Once the code and the data are in the proper place, just run the Python modules under the code folder.
