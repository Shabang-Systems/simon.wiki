  
## Getting Started

Simon is a Python package to support semantic and LLM based search tasks. You interface with it like any other Python library; however, as it relies on an external database for storage services, we have some extra setup steps. 

### Self-Hosted Database
Btw, you can also use an online database service like [[supabase.io|Supabase Database Setup]] or [[neon.tech|Neon Database Setup]].

1. You will need to first setup an instance of Postgresql (**version 15**) on either a remote server or on your local machine.
    - To set it up on your local machine, follow [the instructions available here](https://www.postgresql.org/download/).
    - If setting up remotely, identify and follow the instructions of your cloud provider.

2. After setting up postgres, install the `vector` plugin [available here](https://github.com/pgvector/pgvector) (and already installed on most major cloud providers—just find instructions on how to enable it) to support Simon. 

3. Get the postgres connection credentials (for local installations, they are often `localhost:5432`, username `postgres` and no password; please refer to your distribution's instructions) and OpenAI credentials, and keep it for use in the steps below. 

4. Start your Postgresql instance, and be sure it's ready to receive requests!

### Java
If you would like to perform OCR or textual extraction from PDFs/impges with Simon, you optionally need Java installed/available to run `Tika` which is used for fetching/manipulating external data.

Check that it's available:

```
java -version
```

If not, install is system dependent. Quick fix for Ubuntu + Debian-based distros: `sudo apt install default-jre`. For macOS, run `brew install java` and be sure to follow the "Next Steps"/"Caveats" instructions afterwards.

### Install Simon!
You can install Simon from pypi.

```
pip install simon-search
```

all versions are figured with `Python 3.11`; all versions `>3.9` should be supported.

### Set Environment Variables
(`simon.create_context` requires some (eg. OpenAI, database) secrets. You can store these in a `.env` file just set them as environment variables.)

**To do so, populate [this `.env` file](https://github.com/Shabang-Systems/simon/blob/main/.env.example) and place it in the directory where you run python.**

Values set in your shell will override those in the `.env` file.

### Provision your Database

You need to manually seed the database schema when you're first setting up. To do this, fill out the environment variables found in `.env.example` [available at this link](https://github.com/Shabang-Systems/simon/blob/main/.env.example) into the `.env` file in any local directory, then run in the *same directory* in which you have your `.env` file:

```
simon-setup
```

to setup your database. If the program exits without error, you are good to go.

As with before, you can use the `export` directive in your bash shell or inline variable configuration to override or obviate the need to create an `.env` file:

### Run the code!

You are now ready to ~~rock~~ Simon! Follow the usage examples in `tutorial.py` [available here](https://github.com/Shabang-Systems/simon/blob/main/examples/tutorial.py) get a full overview of the Python API.