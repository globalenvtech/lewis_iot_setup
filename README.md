# SensorThings API (STA) IoT Setup

Go to <a href="https://globalenvtech.github.io/sta_iot_setup" target="_blank">globalenvtech.github.io/sta_iot_setup</a> to see the manual.

## Working with the repository

1. Install git following instruction [here](https://git-scm.com/install/)

2. Go to the directory that you want the repository to be located. Clone the repository using the following git command. 
    ```
    git clone https://github.com/globalenvtech/sta_iot_setup.git
    ```

3. Go into the sta_iot_setup folder. You will see the following file structure.
    ```
    sta_iot_manual
        |--- docs
        myst.yml
    .git
    .github
    LICENSE
    README.md
    .gitignore
    ```
4. The sta_iot_manual is an e-book that can be used by the Python library jupyter-book to generate a static website that can be hosted on Github-pages. You can visit the page at <a href="https://globalenvtech.github.io/sta_iot_setup" target="_blank">globalenvtech.github.io/sta_iot_setup</a>.

5. Modify the .md files in the sta_iot_manual/docs folders to update the book.

6. To add new pages. Create a new page e.g. new_page.md in the docs folder and copy the dummy content from below into the file. 
    ```
    # New Information
    This is some new information
    ```

7. Add the page in the sta_iot_manual/myst.yml file like the following under the toc section.
    ```
    toc:
        - file: docs/intro.md
        - file: docs/setup_ha.md
        - file: docs/new_page.md
    ```

8. For more information about using jupyter book refer to [here](https://jupyterbook.org/stable/)

9. Go to the sta_iot_setup directory and commit and sync the changes using the following command.
    ```
    git add .
    git commit -m "YOUR COMMIT MESSAGE"
    git push -u origin main
    ```

10. The changes will be committed and the e-book webpage will be automatically re-deploy using github workflow.