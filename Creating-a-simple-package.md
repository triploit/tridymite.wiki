Tridymite uses repositories on GitHub/BitBucket/... as packages, but to install them, you need two files:
`package.yaml` and `package.sh`.
They need to be placed into a directory called `pkg/` in the root directory of the project.

# Creating the `package.yaml`

The `package.yaml` is the configuration file for the package. Here is an example file:

```yaml
name: "Tridymite"
decription: "Just a really short description."
information: >
    Here comes really long textes, that describe what you can do with this package,
    maybe some help. Like a little man page. Or just create a man page for this
    program, install it (as a product) and let the user know how to see the man page.

    For example:
    
    Install packages from GitHub, GitLab or other Git-Servers by using Tridymite!
    Try it:

        tridy install user:repo@server
        tridy install triploit:tridymite@github.com
    
    You can leave off the @server. GitHub is the standard Git server. So
    this will also work:

        tridy install user:repo
        tridy install triploit:tridymite


dependencies: # declaring dependencies
    - user:repo@github

products: # moving directories and binaries to their place
    - ./config_direcotry: "/usr/opt/program/config_directory"
    - ./binary: "/usr/opt/program/binary"

links: # linking files if necessary
    - /usr/opt/program/binary: "/usr/share/binary"
```

| Option | Description |
| - | - | - |
| `name:` | Set the name of the project. |
| `description:` | Give a really short description. |
| `information:` | Write as much information here, as you want. |
| `dependencies:` | Write a list of all dependencies this project has. For now, only tridymite packages are supported. |
| `products:` | Will move files or folders with root rights to specified destinations. |
| `links:` | This will link binaries and folders where you want to. |

# Creating the `package.sh`

This is a lot easier than the `package.yaml`, but be aware that you aren't allowed to execute commands as root here.

A build script could look like this (if the project is a CMake project):

```sh
function build {
    cmake .
    make
}
```

or this could be a C/C++ project without CMake or make:

```sh
function build {
    g++ main.cpp -o project.out
}
```

If you want to create configuration files, do it here and move them with the `products` option in the `package.yaml`:

```sh
function build {
    mkdir project/
    mkdir project/bin
    touch project/conf.cfg

    g++ main.cpp -o project/bin/project_bin
}
```

and the (end of the) `package.yaml`:

```yaml
products:
    - ./project/: /usr/share/project/

links:
    - /usr/share/project/bin/project_bin: /usr/bin/project_bin
```

After that your package is ready to be installed!