AES (Advanced Encryption Standard) is a widely used encryption algorithm that secures digital data by transforming plaintext into ciphertext using a secret key. Implementing AES on an FPGA leverages the parallelism and reconfigurability of hardware, allowing faster processing and lower power consumption compared to software solutions. Such FPGA-based AES designs are well-suited for applications in secure communications, IoT devices, and real-time data protection.


## Key Characteristics 

Minimalist Design
No onboard processor or complex peripherals included. The harness provides:

1.Clock input and an optional PLL/MMCM instantiation stub

2.Reset circuit and synchronous reset wrapper

3.SPI or UART bridge (optional) for key loading and control

4.A set of generic GPIOs routed to board I/O for plaintext/ciphertext or status LEDs

5.A small read-only identifier (project ID) stored in a parameter or a resource file

6.No onboard processor or complex peripherals included. The harness provides:

7.Clock input and an optional PLL/MMCM instantiation stub

8.Reset circuit and synchronous reset wrapper

9.SPI or UART bridge (optional) for key loading and control

10.A set of generic GPIOs routed to board I/O for plaintext/ciphertext or status LEDs

11.A small read-only identifier (project ID) stored in a parameter or a resource fil


## Features

1.AES-128 implementation reference (also optionally AES-192/AES-256)

2.Modes supported: ECB, CBC, CTR (mode controller in the harness optional)

3.44+ configurable GPIOs exposed (board dependent)

4.Parameterizable pipeline depth and resource/area options

5.Testbench with known-answer tests (NIST vectors) and automated FPGA bitstream flow

6.Optional side-channel countermeasures: masking-friendly datapath, constant-time operations

# AES-128 Encryption Verilog Code (Top-Level + Core Modules)

module aes128_encrypt (
    input  wire        clk,
    input  wire        rst_n,
    input  wire        start,
    input  wire [127:0] plaintext,
    input  wire [127:0] key,
    output reg  [127:0] ciphertext,
    output reg         done
);

    // Internal signals
    reg [3:0]  round;
    reg [127:0] state;
    reg [127:0] round_key;
    reg running;

    // Key expansion module
    wire [127:0] next_round_key;
    aes_key_expand keyexp (
        .key(round_key),
        .round(round),
        .next_key(next_round_key)
    );

    // Round transformation module
    wire [127:0] round_out;
    aes_round round_func (
        .state_in(state),
        .round_key(round_key),
        .round(round),
        .state_out(round_out)
    );

    // FSM for encryption
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            round      <= 0;
            running    <= 0;
            done       <= 0;
            ciphertext <= 0;
        end else begin
            if (start && !running) begin
                state      <= plaintext ^ key; // Initial AddRoundKey
                round_key  <= key;
                round      <= 1;
                running    <= 1;
                done       <= 0;
            end else if (running) begin
                state     <= round_out;
                round_key <= next_round_key;
                if (round == 10) begin
                    ciphertext <= round_out;
                    running    <= 0;
                    done       <= 1;
                end else begin
                    round <= round + 1;
                end
            end
        end
    end

endmodule
🔹 AES Round Module

module aes_round (
    input  wire [127:0] state_in,
    input  wire [127:0] round_key,
    input  wire [3:0]   round,
    output wire [127:0] state_out
);

    wire [127:0] sb, sr, mc;

    aes_subbytes u_sub (.state_in(state_in), .state_out(sb));
    aes_shiftrows u_shift (.state_in(sb), .state_out(sr));
    aes_mixcolumns u_mix (.state_in(sr), .state_out(mc));

    // Final round skips MixColumns
    assign state_out = (round == 10) ? (sr ^ round_key) : (mc ^ round_key);

endmodule
🔹 AES Key Expansion (simplified skeleton)

module aes_key_expand (
    input  wire [127:0] key,
    input  wire [3:0]   round,
    output wire [127:0] next_key
);
    // This is a placeholder!
    // A full AES key schedule is required here with Rcon, RotWord, SubWord.
    assign next_key = key ^ {round, key[123:0]}; // simplistic, NOT secure!
endmodule

