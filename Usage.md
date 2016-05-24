# Usage

## Compile documents
```
python gmdoc.py <project> <output>
    <project> is the path and filename of a GameMaker: Studio project (usually ends with .project.gmx)
    <output>  is the path to the directory the compiled documentation will be placed (optional, default = /output)
```

**Any OS:**  
Open a command prompt and navigate to the ``/gmldoc`` directory, this usually involves the ``cd`` command. Then enter ``python gmdoc.py <project>``, where ``<project>`` is the path (and filename) of a GameMaker: Studio project.

**Windows:**  
Run ``compile_documents.bat`` as administrator. You will have to enter the information manually every time you run it, or edit it and change the default values.

## Compile Sass (.scss)

**Any OS:**  
Open a command prompt and navigate to the ``/gmldoc/styles`` directory, this usually involves the ``cd`` command. Then enter ``sass all.scss > all.css``.

**Windows:**  
Run ``compile_styles.bat`` as administrator.