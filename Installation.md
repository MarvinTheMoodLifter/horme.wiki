# 📦 Installation

Follow the steps below to get Horme up and running on your system.

## Building

### Prerequisites

Before you begin, make sure you have the following prerequisites:

> [!NOTE]
> **Rust**: Horme is built using the Rust programming language, so you need to have Rust installed on your system. Follow the [official guide](https://www.rust-lang.org/tools/install) to install the Rust toolchain.

## 📜 Step-by-Step instructions
1. Clone the Repository

First, clone the Horme repository from GitHub. Open your terminal and run the following command:

```bash
git clone https://github.com/MarvinTheMoodLifter/horme.git
```

2. Navigate to the Project Directory

Navigate to the directory where you cloned the repository:

```bash
cd horme
```

3. Build the Project

Run the following command to build Horme in release mode:

```bash
cargo build --release
```

This will compile the project and create an executable binary.

4. Locate the Executable Binary

Once the build process is complete, you can find the executable binary in the target/release directory.

5. Run the Application

To run the application, execute the binary from the terminal:

```bash
./target/release/horme
```

You should now see the Horme command-line interface, ready to help you manage your tasks.

## Troubleshooting

If you encounter any issues during installation, consider the following tips:

- Ensure that Rust is correctly installed and that the cargo command is available in your terminal.
  - type `cargo` in the terminal, you should see the help message.
- Check for any error messages during the build process and consult the Rust documentation for troubleshooting tips.
- If you still face issues, feel free to open an issue on my GitHub repository for further assistance.

Next Steps

Now that you have Horme installed, check out the Quick Start Guide to learn how to manage your tasks.