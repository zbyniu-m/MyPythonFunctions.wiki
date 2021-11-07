## File codes:

import glob<br>
import os<br>
<br>
def get_the_newest_file_from_dir(path: str, file_format = None ) -> str:<br>
    if file_format:<br>
        pathforglob = path + '*.' + file_format<br>
    else:<br>
        pathforglob = path + '*'<br>
    list_of_files = glob.iglob(pathforglob)  # * means all if need specific format then *.csv<br>
    latest_file = max(list_of_files, key=os.path.getctime)<br>
    return latest_file<br>

