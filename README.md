# 4_1_-Multiplexer-Implementation-in-Spartan-7-FPGA
# EXP NO: 1.B 4:1 Multiplexer Implementation in Spartan-7 FPGA
# Aim
To design, synthesize, and implement a 4:1 Multiplexer using Verilog HDL on a Spartan-7 FPGA using Xilinx Vivado Design Suite.

# Apparatus Required
| S.No | Column 2        | Column 3                              |
|------|-------          |----------                             |
|  1   | FPGA Board      | Xilinx Spartan-7 development board    |
|  2   | Software        | Xilinx Vivado Design Suite            |
|  3   | Cable           | USB Programming Cable (JTAG/USB-JTAG) |


# Theory
A 4:1 multiplexer selects one of four data inputs (i0..i3) and routes it to a single output y, based on two select lines sel[1:0].

# Truth table

| S1   | S0  | Y  |
|------|-----|----|
|  0   | 0   | D0 |
|  0   | 1   | D1 |
|  1   | 0   | D2 |
|  1   | 1   | D3 |

# Procedure (Vivado Design Suite)
Create Project

Open Vivado → Create New Project.
Name project MUX_4to1_Spartan7. Select RTL Project, enable Do not specify sources at this time (or add immediately).
Choose the correct Spartan-7 device/board for your hardware.
Create Design Source

Flow Navigator → Add Sources → Add or Create Design Sources.
Create file mux4to1.v and type the Verilog code.
Add Constraints

Add XDC file mux4to1.xdc and map inputs/outputs to board pins.
Synthesize & Implement
Run Synthesis → inspect warnings/errors.
Run Implementation → review timing and utilization.
Generate Bitstream & Program
Generate Bitstream.
Open Hardware Manager → connect to target → Program device with .bit file.
Verify outputs on LEDs/scope.

# Verilog Program (mux4to1.v)
```
`timescale 1ns / 1ps
module mux4to1 (
     input wire A,
    input wire B,
    input wire C,
    input wire D,
    input wire S0,
    input wire S1,
    output reg Y
);
    always @(*) begin
case({S1,S0}) 
2'b00 : Y = A;
2'b01 : Y = B;
2'b10 : Y = C;
2'b11 : Y = D;
default : Y = 1'b0;
endcase
        
    end
endmodule
```
# Testbench Code:
```
// Testbench Skeleton
`timescale 1ns/1ps
module tb_mux;

    // Declare testbench signals
    reg A, B, C, D;
    reg S0, S1;
    wire Y;

    // Instantiate DUT
    mux uut (
        .A(A), .B(B), .C(C), .D(D),
        .S0(S0), .S1(S1),
        .Y(Y)
    );

    initial begin
         #10;A=1;B=0;C=0;D=0;S0=1;S1=1;
       #10;A=0;B=1;C=1;D=0;S0=0;S1=1;
       #10;A=0;B=0;C=0;D=1;S0=1;S1=0;
       #10;A=1;B=1;C=1;D=1;S0=0;S1=0;
        #10 $stop;
    end

endmodule
```
# Constraint file for Seven-Segment Display
```
set_property -dict {PACKAGE_PIN V2 IOSTANDARD LVCMOS33} [get_ports {I[0]}]
set_property -dict {PACKAGE_PIN U2 IOSTANDARD LVCMOS33} [get_ports {I[1]}]
set_property -dict {PACKAGE_PIN U1 IOSTANDARD LVCMOS33} [get_ports {I[2]}]
set_property -dict {PACKAGE_PIN T2 IOSTANDARD LVCMOS33} [get_ports {I[3]}]
set_property -dict {PACKAGE_PIN K2 IOSTANDARD LVCMOS33} [get_ports {sel[0]}]
set_property -dict {PACKAGE_PIN K1 IOSTANDARD LVCMOS33} [get_ports {sel[1]}]
set_property -dict {PACKAGE_PIN G1 IOSTANDARD LVCMOS33} [get_ports {y}]
```
# FPGA Implementation Output

![4x1 mux](https://github.com/user-attachments/assets/26aa6934-474e-43f7-9b2b-49d4d11f18fe)

# Conclusion
The 4:1 multiplexer was successfully designed,synthesized, and implemented (bitstream generated) in the Spartan-7 FPGA. The output matches the expected truth table.
