   
    The -e flag stands for “environment”. This sets the environment variable POSTGRES_PASSWORD 
    The -p flag stands for “publish”. This allows you to bind your local machine’s port 5433 to the container port 5432.
    The -d stands for “detach”. This tells Docker run the indicated image in the background and print the container ID. When you use this command, you will still be able to use the terminal to run other commands, otherwise, you would need to open a new terminal.