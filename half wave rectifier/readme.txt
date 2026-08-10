# 🔌 Half Wave Rectifier Using Verilog

## 📌 Project Description

This project implements a **Half Wave Rectifier** using Verilog HDL.

A half wave rectifier is an electronic circuit that allows one half-cycle of an AC input signal to pass while blocking the other half-cycle.

In a conventional circuit, a diode is used for rectification. In this Verilog project, the behavior of the rectifier is modeled digitally.

The operation is:

```text
Positive input → Output follows input
Negative input → Output becomes zero
```

Therefore:

```text
Vout = Vin, when Vin > 0
Vout = 0,   when Vin <= 0
```

---

## 🎯 Objective

The objectives of this project are:

* To understand the working principle of a half wave rectifier.
* To model the rectifier using Verilog HDL.
* To create a Verilog testbench.
* To test positive and negative input values.
* To verify the rectified output through simulation.

---

## 🔧 Input and Output

| Signal |  Width | Type   | Description             |
| ------ | -----: | ------ | ----------------------- |
| `Vin`  | 8 bits | Input  | Signed input signal     |
| `Vout` | 8 bits | Output | Rectified output signal |

The input is signed so that both positive and negative values can be represented.

---

## ⚙️ Working Principle

The half wave rectifier passes only the positive portion of the input.

### Positive Input

When:

```text
Vin > 0
```

the output follows the input:

```text
Vout = Vin
```

### Negative Input

When:

```text
Vin <= 0
```

the output is:

```text
Vout = 0
```

---

## 📊 Truth Table

| Input `Vin` | Output `Vout` |
| ----------: | ------------: |
|          +5 |            +5 |
|          +3 |            +3 |
|          +2 |            +2 |
|           0 |             0 |
|          -2 |             0 |
|          -3 |             0 |
|          -5 |             0 |

---

## 📈 Waveform Concept

The input contains both positive and negative portions:

```text
Input:

       /\
      /  \
-----/----\------/----\-----
    /      \    /      \
   /        \  /        \
              \/
```

The half wave rectifier removes the negative portion:

```text
Output:

       /\
      /  \
-----/----\------------/-----
    /      \          /  \
   /        \        /    \
```

Therefore, only the positive half-cycles appear at the output.

---

## 💻 Verilog Code

```verilog
module half_wave_rectifier (
    input signed [7:0] Vin,
    output reg signed [7:0] Vout
);

always @(*) begin
    if (Vin > 0)
        Vout = Vin;
    else
        Vout = 0;
end

endmodule
```

---

## 🧪 Testbench

The testbench applies positive, zero, and negative input values to verify the rectifier.

```verilog
`timescale 1ns/1ps

module half_wave_rectifier_tb;

    reg signed [7:0] Vin;
    wire signed [7:0] Vout;

    half_wave_rectifier uut (
        .Vin(Vin),
        .Vout(Vout)
    );

    initial begin

        $monitor("Time=%0t | Vin=%d | Vout=%d",
                 $time, Vin, Vout);

        Vin = 0;   #10;
        Vin = 2;   #10;
        Vin = 5;   #10;
        Vin = 3;   #10;
        Vin = 0;   #10;
        Vin = -3;  #10;
        Vin = -5;  #10;
        Vin = -2;  #10;
        Vin = 0;   #10;

        $finish;
    end

endmodule
```

---

## 📈 Simulation Output

```text
Time=0  | Vin=  0 | Vout=  0
Time=10 | Vin=  2 | Vout=  2
Time=20 | Vin=  5 | Vout=  5
Time=30 | Vin=  3 | Vout=  3
Time=40 | Vin=  0 | Vout=  0
Time=50 | Vin= -3 | Vout=  0
Time=60 | Vin= -5 | Vout=  0
Time=70 | Vin= -2 | Vout=  0
Time=80 | Vin=  0 | Vout=  0
```

---

## 🔄 Result

The simulation shows that:

```text
Positive input → Positive output
Negative input → Zero output
```

For example:

```text
Vin = +5 → Vout = +5
Vin = -5 → Vout =  0
```

Thus, the negative half-cycle is blocked while the positive half-cycle is passed to the output.

---

## 🛠️ Tools Used

* Verilog HDL
* Icarus Verilog
* ModelSim / Vivado
* GTKWave
* GitHub

---

## 📁 Project Structure

```text
half-wave-rectifier-verilog/
│
├── README.md
├── half_wave_rectifier.v
├── half_wave_rectifier_tb.v
└── output/
    └── simulation_output.txt
```

---

## ▶️ How to Run Using Icarus Verilog

### Step 1: Compile

```bash
iverilog -o rectifier_sim half_wave_rectifier.v half_wave_rectifier_tb.v
```

### Step 2: Run

```bash
vvp rectifier_sim
```

The simulation output will be displayed in the terminal.

---

## 📈 Waveform

You can also generate a waveform using GTKWave.

The waveform should show:

```text
Vin:   positive → zero → negative
              ↓
Vout:  positive → zero → zero
```

Save a screenshot of the waveform as:

```text
output/waveform.png
```

and upload it to GitHub.

---

## 🎯 Conclusion

The Half Wave Rectifier was successfully modeled and verified using Verilog HDL.

The simulation confirms that the positive portion of the input signal appears at the output, while the negative portion is blocked.

This project demonstrates the behavioral modeling of a basic rectification circuit using Verilog HDL.
