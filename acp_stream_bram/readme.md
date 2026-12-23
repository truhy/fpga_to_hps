# ACP stream BRAM

## Overview

A project for the Terasic DE10-Nano development board to test data transfers from FPGA to HPS using the FPGA-to-HPS bridge and ACP.

The project is of two parts:

HPS software (C standalone prorgam):<br />
A program with master role to manage the transfer and process the data.

FPGA hardware logic design (Verilog and Intel IP):<br />
A design with slave role to transfer data from FPGA to HPS over the FPGA-to-HPS bridge (F2H bridge) and Accelerator Coherency Port (ACP).  Data is transferred from FPGA embedded RAM (as block RAM) to HPS SDRAM.

## Results

Highest throughput rate achieved:
- F2H bridge + ACP, 128-bit, 200MHz, 128MB: **775.01 MByte/s**


For more results see the Excel file in the results folder.

## Guide

You can find the guide on my website:
[https://truhy.co.uk](https://truhy.co.uk)

## License

This project contains various open source licences.  My original code is mostly at the root level which is licensed under the terms of the MIT license, but this project includes Third-party components (e.g. CMSIS, FreeRTOS, etc) which I try to keep them within their own folder to separate their license.
