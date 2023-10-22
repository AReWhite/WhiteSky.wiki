# Welcome to the WhiteSky wiki!
# Circular Printing Program（循环打印程序）

This is a program that performs circular printing function. Although it may seem useless, it can be used as a demonstration or a learning tool<br>（这是一个执行循环打印功能的程序，虽然看起来没有什么用处，但它可以作为演示或学习工具）.

作者（Author）: ReWhite <br>
日期（Date）: 2023.10.22

## Introduction（简介）

The Circular Printing Program is designed to continuously print a specified text along with the current time. It allows customization of the text, printing interval, and the number of iterations<br>（循环打印程序旨在连续打印指定的文本和当前时间，允许自定义文本、打印间隔以及迭代次数）.

## Usage（使用）

To run the program, execute the script using Python<br>（要运行该程序，请使用Python执行脚本）:

```bash
python circular_printing.py
```

The program will start running and display the default text ("Hello World") along with the current time. The default printing interval is set to 3 seconds<br>（程序开始运行后，将显示默认文本（"Hello World"）以及当前时间。默认的打印间隔为3秒）.

## Customization（自定义）

The following commands can be entered during program execution to customize its behavior<br>（在程序执行过程中，可以输入以下命令来自定义其行为）:

- `stop`: Stops the program from running<br>（停止程序运行）.
- `reload`: Reloads the program, allowing changes to take effect immediately<br>（重新加载程序，使更改立即生效）.
- `sleep <seconds>`: Sets the printing interval to the specified number of seconds<br>（将打印间隔设置为指定的秒数）.
- `text <text>`: Sets the text to be printed to the specified input<br>（将要打印的文本设置为指定的输入）.
- `end <count>`: Sets the number of iterations the program should perform before stopping<br>（设置程序在停止之前应执行的迭代次数）.
- `list`: Lists available commands and their descriptions<br>（列出可用命令及其描述）.

During program execution, you can enter any of these commands followed by their respective arguments to modify the program's behavior<br>（在程序执行过程中，您可以输入任何这些命令，后跟它们各自的参数，以修改程序的行为）.

## Example（示例）

Here's an example of how to use the Circular Printing Program<br>（以下是使用循环打印程序的示例）:

```bash
python circular_printing.py
```

Once the program starts running, it will display the default text ("Hello World") along with the current time. You can then enter commands to customize various aspects of the program<br>（一旦程序开始运行，它将显示默认文本（"Hello World"）以及当前时间。然后，您可以输入命令来自定义程序的各个方面）.

For example, to set the printing interval to 5 seconds, you can enter the command `sleep 5`. To change the text to be printed to "Welcome", you can enter the command `text Welcome`. And to specify the number of iterations before the program stops, you can enter the command `end 10`<br>（例如，要将打印间隔设置为5秒，您可以输入命令 `sleep 5`。要更改要打印的文本为"Welcome"，您可以输入命令 `text Welcome`。并且要指定程序停止之前的迭代次数，您可以输入命令 `end 10`）.

Feel free to experiment with different commands and parameters to explore the functionalities of the program<br>（请随意尝试不同的命令和参数，以探索该程序的功能）.