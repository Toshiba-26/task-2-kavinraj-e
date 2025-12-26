checkfile.sh
#!/bin/bash

echo -n "Enter the filename: "
read filename

if [ -e "$filename" ]; then
    echo "File '$filename' exists in the current directory."
else
    echo "File '$filename' does NOT exist in the current directory."
fi

1.Create the script
  nano checkfile.sh
2.Give execute permission
  chmod +x checkfile.sh
3.Run the script
  ./checkfile.sh
