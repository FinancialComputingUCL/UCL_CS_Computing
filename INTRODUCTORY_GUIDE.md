# UCL GPU Lab Machines Guide

---

## Start here

You will do 8 things:

1. **Look** at what the lab offers.
2. **Make** Python 3.11 your default Python, forever.
3. **Put** `~/.local/bin` on your PATH.
4. **Install** `uv`.
5. **Make** a clean Python environment with `uv`.
6. **Install** packages in it.
7. *(When needed)* **List** your environments.
8. *(When needed)* **Delete** an environment.

### Useful links

#### Which GPU can I use? (UCL CS)

| Page | Use it to... |
|---|---|
| [GPU access (overview)](https://tsg.cs.ucl.ac.uk/gpu-access/index.html) | See all 3 options: lab machines, timeshare machines, remote workstations |
| [GPUs (lab machines and Blaze)](https://tsg.cs.ucl.ac.uk/gpus/index.html) | Machine names, ssh, `nvidia-smi`, `CUDA_VISIBILITY`, Python setup |
| [Labs](https://tsg.cs.ucl.ac.uk/labs-2/index.html) | Lab rooms, opening hours, login, reboot times |
| [Timeshare GPU machines](https://tsg.cs.ucl.ac.uk/timeshare-gpus/index.html) | Details for `blaze`, `cream`, `vanilla`. Check the exact hostnames here. |
| [Remote GPU workstations](https://tsg.cs.ucl.ac.uk/remote-gpu-workstations/index.html) | Bookable workstations with bigger GPUs |
| [Lab status](https://tsg.cs.ucl.ac.uk/lab-status/index.html) | See which lab machines are on and in which OS |
| [High Performance Computing](https://hpc.cs.ucl.ac.uk/) | The HPC service. Taught students usually do not get access. |

#### Getting in and getting help (UCL CS)

| Page | Use it to... |
|---|---|
| [Working from home (ThinLinc)](https://tsg.cs.ucl.ac.uk/working-from-home/index.html) | Connect from outside the CS network |
| [Reset password](https://tsg.cs.ucl.ac.uk/reset-password/index.html) | Fix your **CS** password |
| [Contact the TSG](https://tsg.cs.ucl.ac.uk/contact-us/index.html) | Ask the Technical Support Group for help |
| [CS storage](https://tsg.cs.ucl.ac.uk/cs-storage/index.html) | Home folder and quota. Read this if installs fail on disk space. |
| [Software](https://tsg.cs.ucl.ac.uk/software/index.html) | What is installed. Software requests go to `request@cs.ucl.ac.uk`, at least 2 weeks ahead. |
| [Apply for a VM](https://tsg.cs.ucl.ac.uk/apply-for-a-vm/index.html) | Ask for a virtual machine |

#### Tools used in this guide

| Page | Use it to... |
|---|---|
| [uv documentation](https://docs.astral.sh/uv/) | Every `uv` command and option |
| [PyTorch install selector](https://pytorch.org/get-started/locally/) | Get the right `uv pip install torch ...` line for your CUDA (Part 6) |

### Words you need

| Placeholder | Means |
|---|---|
| `<USERNAME>` | Your **CS** username. Not your UCL login. |
| `<HOME>` | Your home directory. Type `echo $HOME` to see it. |
| `<LAB_HOSTNAME>` | A lab machine name ending in `-l`, like `canada-l`. |
| `<ENV_NAME>` | A name you choose for your environment, like `base-env`. |

> **Replace** every placeholder with your own value. **Do not copy them literally.**

---

## Part 0. What the lab gives you

*Source pages:* `tsg.cs.ucl.ac.uk/gpus/` and `tsg.cs.ucl.ac.uk/labs-2/`.

### What is available

- **Lab 1.21**: about 30 PCs with an RTX 4060 or 4070 Super Ti. *(The two pages disagree. Check with `nvidia-smi`.)*
- **Lab 1.05**: about 24 PCs with an RTX 3090 (24 GB).
- **Timeshare machines**: `blaze`, `cream`, `vanilla`. Better for long jobs.
- **Remote workstations**: bookable. See the TSG site.

### Machine names

- Ends in **`-l`** = booted into **Linux**. You can use it remotely.
- Ends in **`-w`** = booted into **Windows**. You cannot use it remotely.

### Rules of the road

- Lab PCs are **shared**. Someone may already be using the GPU.
- They **reboot Monday and Thursday evenings** (about 19:30 to midnight). Also at other times.
- Run long jobs **overnight or at weekends**. Avoid Mon and Thu evenings.
- Your login is the **CS** username and password. Not the UCL one.

### How to connect

#### On the CS network

```
ssh -l <USERNAME> <LAB_HOSTNAME>.cs.ucl.ac.uk
```

#### Off the CS network

*Jump through the gateway:*

```
ssh -l <USERNAME> -J <USERNAME>@knuckles.cs.ucl.ac.uk <LAB_HOSTNAME>.cs.ucl.ac.uk
```

### Is the GPU busy?

```
nvidia-smi
```

*If a process is listed, someone is using that GPU.*

---

## Part 1. Find out which Python you have

*Log in to a lab machine first.*

### Check your current Python

```
python3 --version
which python3
```

*You will probably see `/usr/bin/python3` and an old version (like 3.9).* We want a newer one.

### Find the lab's Python versions

#### See what the lab installed

```
ls /opt/Python
```

*You will see files like `Python-3.11.5_Setup.csh`.* Those are setup scripts.

#### Read the one you want

```
cat /opt/Python/Python-3.11.5_Setup.csh
```

### What the setup script does

- Puts `/opt/Python/Python-3.11.5/bin` at the **front** of `PATH`.
- Puts `/opt/Python/Python-3.11.5/lib` at the **front** of `LD_LIBRARY_PATH`.
- Sets `PYTHON311_HOME`.

> **The catch:** it only works **for the current session**. Close the terminal and it is gone. So we make it permanent in Part 2.

### Quick test, one session only (optional)

```
source /opt/Python/Python-3.11.5_Setup.csh
python3 --version
```

> If it complains "run csh before sourcing", type `csh` first, then source it.

---

## Part 2. Make Python 3.11 permanent

### Which file to edit

#### Do NOT edit `~/.cshrc`

> Open it and you will see: **"Do not edit this file"**. It just loads a master file owned by UCL. **Leave it alone.**

#### Use `~/.uclcs-csh-options` instead

*This is the file UCL made for your own settings.*

### Why `CS_PRE_PATH` and not `CS_XTRA_PATH`?

> **This is the trap.** Read it once.

| Variable | What the master file does |
|---|---|
| `CS_XTRA_PATH` | **Adds your folder at the END** of PATH. |
| `CS_PRE_PATH` | **Adds your folder at the FRONT** of PATH. |

The example file only mentions `CS_XTRA_PATH`. But with that, the old `/usr/bin/python3` is found **first** and wins. You want the front. So use **`CS_PRE_PATH`**.

*(You can verify this yourself: `grep -n 'CS_PRE_PATH\|CS_XTRA_PATH' /opt/UCLCScore/lib/dotfiles/master.cshrc`.)*

> **Also:** do not use `set path = ( ... )` in the options file. The master file rebuilds `path` **after** reading your options, so it would be overwritten.

### Steps

#### Step 2.1. Check your shell is csh/tcsh

```
echo $SHELL
```

*You should see something ending in `csh`.* If you see **`bash`**, this part does not apply as written.

#### Step 2.2. Check that the options file exists

```
ls -la ~/.uclcs-csh-*
```

- If you only see `.example` files, **create** the real one:

```
cp ~/.uclcs-csh-options.example ~/.uclcs-csh-options
```

- If `~/.uclcs-csh-options` already exists, **back it up**:

```
cp ~/.uclcs-csh-options ~/.uclcs-csh-options.bak
```

#### Step 2.3. Add two lines at the end of the file

```
echo 'set CS_PRE_PATH  = ( /opt/Python/Python-3.11.5/bin )' >> ~/.uclcs-csh-options
echo 'set CS_XTRA_LPATH = ( /opt/Python/Python-3.11.5/lib )' >> ~/.uclcs-csh-options
```

#### Step 2.4. Check them

```
grep -n '^set CS_' ~/.uclcs-csh-options
```

*You should see exactly those two lines, uncommented.*

#### Step 2.5. Log out and back in

Log out **completely**. Then log back in. **A new tab is not enough.** The file is only read at login.

#### Step 2.6. Test it

```
where python3
python3 --version
echo $PATH
echo $LD_LIBRARY_PATH
```

*You want:*

- `where python3` lists `/opt/Python/Python-3.11.5/bin/python3` **first**.
- `python3 --version` says `Python 3.11.5`.
- `$PATH` starts with `/opt/Python/Python-3.11.5/bin`.
- `$LD_LIBRARY_PATH` contains `/opt/Python/Python-3.11.5/lib`.

---

## Part 3. Put `~/.local/bin` on your PATH

### Why

> `pip install --user ...` puts programs in `~/.local/bin`. That folder is **not** on PATH by default. So tools you install (like `uv`) say "command not found" even though they are installed.

### Steps

#### Step 3.1. Add the folder to `CS_PRE_PATH`

Change the `CS_PRE_PATH` line so it has **both** folders. Keep it as **one line**. A second `set CS_PRE_PATH` line would replace the first.

```
sed -i 's|^set CS_PRE_PATH .*|set CS_PRE_PATH = ( /opt/Python/Python-3.11.5/bin $HOME/.local/bin )|' ~/.uclcs-csh-options
```

#### Step 3.2. Check it

```
grep -n '^set CS_' ~/.uclcs-csh-options
```

*Expected:*

```
set CS_PRE_PATH = ( /opt/Python/Python-3.11.5/bin $HOME/.local/bin )
set CS_XTRA_LPATH = ( /opt/Python/Python-3.11.5/lib )
```

#### Step 3.3. Log out and back in

Log out and in again (**completely**).

*Then `echo $PATH` now includes `<HOME>/.local/bin`.*

---

## Part 4. Install `uv`

*`uv` is a very fast Python package and environment manager.*

### Steps

#### Step 4.1. Install it

*For your user only:*

```
pip install --user uv
```

> **`--user` matters.** You do not have permission to write to the system folders.

#### Step 4.2. Test it

```
uv --version
```

*It prints a version number.*

### Troubleshooting: "uv: command not found"

*Work through these in order:*

1. **Is it installed?**

   ```
   pip show -f uv | head -20
   ```

   Look at `Location:`. And look for `../../../bin/uv` in the files list.

2. **Is the program file there?**

   ```
   ls -l ~/.local/bin/uv
   ```

3. **Is `~/.local/bin` on PATH?** (Part 3.)

4. **Refresh csh's memory of commands:**

   ```
   rehash
   ```

5. **Run it by full path** to prove it works:

   ```
   ~/.local/bin/uv --version
   ```

6. **Or skip PATH entirely:**

   ```
   python3.11 -m uv --version
   ```

> **Note:** `head` can print `BrokenPipeError` at the end. It is harmless.

---

## Part 5. Create and use an environment

*An environment is a private box of Python packages for one project. It keeps projects from breaking each other.*

### Golden rule: keep all environments in ONE folder

> We use **`~/venvs`**. Every environment goes inside it. This makes listing and deleting easy and safe later (Parts 7 and 8).

### Create an environment

```
mkdir -p ~/venvs
uv venv ~/venvs/<ENV_NAME> --python 3.11
```

*Example:* `uv venv ~/venvs/base-env --python 3.11`

- *You should see:* `Using CPython 3.11.5 interpreter at: /opt/Python/Python-3.11.5/bin/python3.11`.
- The path works from any folder. You do not need to `cd` anywhere first.

### Use an environment

#### Activate it

You are in **csh**. Use the **`.csh`** script. **Not the normal one.**

```
source ~/venvs/<ENV_NAME>/bin/activate.csh
```

*Your prompt now shows `(<ENV_NAME>)`.*

#### Check it

```
which python
python --version
```

*Both should point inside `~/venvs/<ENV_NAME>` and say 3.11.5.*

#### Leave it

```
deactivate
```

#### Every new login

Activation does **not** survive logout. Next time, run `source ~/venvs/<ENV_NAME>/bin/activate.csh` again.

> **Next:** install packages (Part 6). Listing and deleting environments are in Parts 7 and 8. Come back to them when you need them.

---

## Part 6. Work with packages

> Always use **`uv pip`**. **Not plain `pip`.** The environment must be active.

### Everyday commands

| I want to... | Command |
|---|---|
| See what is installed | `uv pip list` |
| Save the exact list | `uv pip freeze` |
| Install one package | `uv pip install numpy` |
| Install several | `uv pip install numpy pandas matplotlib` |
| Install an exact version | `uv pip install "numpy==1.26.4"` |
| Install from a file | `uv pip install -r requirements.txt` |
| Remove a package | `uv pip uninstall numpy` |
| Save for later | `uv pip freeze > requirements.txt` |

> A brand-new environment is **empty**. It does not copy the packages from the lab's big base Python. *That is a feature, not a bug.*

### PyTorch with GPU

#### Step 6.1. Check the CUDA version

*Check the CUDA version your machine supports:*

```
nvidia-smi
```

Look at "CUDA Version" at the top right.

#### Step 6.2. Install PyTorch

**Go to pytorch.org**, pick Pip + Linux + the matching CUDA. Copy the command. Put `uv` in front. *Example only:*

```
uv pip install torch --index-url https://download.pytorch.org/whl/cu121
```

*`cu121` is just an example. Use the one that matches your machine.*

#### Step 6.3. Test it

```
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

*`True` = the GPU is visible. `False` = wrong CUDA build, or no GPU on this machine.*

### Disk space

Your home is on shared network storage. PyTorch with CUDA is several GB. Check the size with:

```
du -sh ~/venvs/<ENV_NAME>
```

*If installs fail, check your quota.*

---

## Part 7. List your environments

### The surprise

> `uv` has **no command that lists environments**. There is no `uv env list`. *(That is a `conda` command.)*
>
> **Why:** `uv venv` just makes a normal folder. `uv` does not keep a register of them.

So you list environments by **looking for the folders**. Three ways, easiest first.

### Three ways to list them

#### Way 1. Look in `~/venvs` (the easy way)

You created every environment there in Part 5. So listing is just:

```
ls ~/venvs
```

Each name you see is one environment. *Sizes:*

```
du -sh ~/venvs/*
```

#### Way 2. Search for them (if you made some elsewhere)

Made an environment outside `~/venvs` by accident? An environment is any folder that contains a file called `pyvenv.cfg`. Search for that file:

```
find ~ -maxdepth 3 -name pyvenv.cfg -exec dirname {} \;
```

*Each line printed is the path of one environment.*

- `-maxdepth 3` keeps the search fast. Your home is on slow shared storage. Raise the number only if you have to.
- To search one project folder instead of everything, replace `~` with that folder.

#### Way 3. Which one am I using right now?

```
printenv VIRTUAL_ENV
```

- It prints the path of the **active** environment.
- It prints **nothing** if no environment is active.

Also check the prompt. It shows `(<ENV_NAME>)` when one is active.

### Look inside one environment

```
cat ~/venvs/<ENV_NAME>/pyvenv.cfg
```

*This shows which Python the environment was built from, and its version.*

### Do not confuse this with `uv python list`

| Command | What it lists |
|---|---|
| `uv python list` | **Python interpreters** that uv can find or download |
| `uv python list --only-installed` | Only the interpreters already on this machine |
| *(no command)* | Your **environments**. Use Way 1, 2 or 3 above. |

---

## Part 8. Delete an environment

### Read this first

> An environment is **just a folder**. Deleting the folder deletes the environment. There is no `uv` command for it.
>
> There is **no undo**. Go slowly. Four steps.

### Steps

#### Step 8.1. Leave the environment

If it is active (prompt shows `(<ENV_NAME>)`), leave it first:

```
deactivate
```

Check nothing is active:

```
printenv VIRTUAL_ENV
```

*It should print **nothing**.*

#### Step 8.2. Find the exact name

Look at your list (Part 7, Way 1):

```
ls ~/venvs
```

*You should see `<ENV_NAME>` in the list.*

Made it somewhere else? Find it with Part 7, Way 2. Then use its **full path** below instead of `~/venvs/<ENV_NAME>`.

#### Step 8.3. Check it is really an environment

```
ls ~/venvs/<ENV_NAME>/pyvenv.cfg
du -sh ~/venvs/<ENV_NAME>
```

- `pyvenv.cfg` exists: it is an environment. **Good.**
- `No such file`: **STOP.** It is not an environment. **Do not delete it.**
- `du -sh` shows how much space it uses. That is what you will get back.

#### Step 8.4. Delete it

```
rm -r ~/venvs/<ENV_NAME>
```

Check it is gone:

```
ls ~/venvs
```

*`<ENV_NAME>` should no longer be in the list.*

### Safety rules

- Type the **full path** of the environment. **Never use `*`.**
- **Do not use `-f`.** It hides the questions that protect you.
- **Never run `rm -r` on `~` or on `~/venvs` itself.** That deletes **all** your environments.
- Want a confirmation prompt for each file? Use `rm -ri ~/venvs/<ENV_NAME>`. It is slow for big environments.

### Troubleshooting

| Problem | Fix |
|---|---|
| `Device or resource busy`, or `.nfsXXXX` files appear | Something still uses the folder. Run `deactivate`, close other terminals using it, wait a minute, run `rm -r ~/venvs/<ENV_NAME>` again. |
| `Permission denied` | You are probably not deleting your own folder. Re-check the path. |
| Prompt still shows `(<ENV_NAME>)` after deleting | Run `deactivate`. If that fails, log out and in again. |
| Disk space did not drop much | `uv` keeps a separate download cache. See below. |

### Extras

#### Optional. Free the `uv` cache too

`uv` keeps downloaded packages in a cache. Deleting an environment does **not** clear it. *See where it is and how big:*

```
uv cache dir
du -sh `uv cache dir`
```

*Clear it:*

```
uv cache clean
```

> Safe to do. Later installs just download again, so they are slower once.

#### Start fresh

To rebuild with the same name, delete it, then create it again (Part 5):

```
rm -r ~/venvs/<ENV_NAME>
uv venv ~/venvs/<ENV_NAME> --python 3.11
```