# APB-Slave-with-FIFO-Memory-using-SystemVerilog-

## Introduction

The Advanced Peripheral Bus (APB) is a simple and low-power communication protocol used in System-on-Chip (SoC) designs for connecting peripherals such as UART, timers, and GPIOs. APB is part of the AMBA protocol family and is widely used because of its simple architecture and easy implementation.

In this project, an APB Slave with FIFO (First In First Out) memory was designed using SystemVerilog. The design supports read and write operations through APB protocol communication. FIFO memory is used for temporary storage of data while maintaining the order of data transfer.

The project was implemented and simulated in Vivado to verify correct APB timing and functionality.

---

## Working Principle

The APB Slave consists of:

* APB interface signals
* FIFO memory
* FSM (Finite State Machine)
* Read and write control logic

### APB Signals Used

* `PCLK` → Clock signal
* `PRESET` → Reset signal
* `PSEL` → Slave select
* `PENABLE` → Enables transfer
* `PWRITE` → Selects read/write operation
* `PADDR` → Address signal
* `PWDATA` → Write data from master
* `PRDATA` → Read data to master
* `PREADY` → Indicates transfer completion

### FSM States

The design uses three major states:

1. IDLE
2. SETUP
3. ACCESS

### Setup Phase

During the setup phase:

* `PSEL = 1`
* `PENABLE = 0`

The address and control signals are prepared.

### Access Phase

During the access phase:

* `PSEL = 1`
* `PENABLE = 1`

The actual data transfer takes place.

### FIFO Operation

FIFO memory stores incoming data sequentially.

* First written data is read first.
* Supports both write and read operations.

### code:
       module apb_slave_fifo (
    input         PCLK,
    input         PRESET,
    input         PSEL,
    input         PENABLE,
    input         PWRITE,
    input  [7:0]  PADDR,
    input  [7:0]  PWDATA,

    output reg [7:0] PRDATA,
    output reg       PREADY
    );
    reg [7:0] fifo [0:3];
    reg [1:0] wr_ptr;
    reg [1:0] rd_ptr;
    reg [2:0] count;
    parameter IDLE  = 2'b00,
              SETUP = 2'b01,
              ACCESS = 2'b10;

    reg [1:0] state;
    always @(posedge PCLK or posedge PRESET) begin

        if(PRESET) begin

            state   <= IDLE;

            wr_ptr  <= 0;
            rd_ptr  <= 0;
            count   <= 0;

            PRDATA  <= 0;
            PREADY  <= 0;

        end

        else begin

            case(state)
                IDLE: begin

                    PREADY <= 0;

                    if(PSEL && !PENABLE)
                        state <= SETUP;

                end
                SETUP: begin

                    if(PSEL && PENABLE)
                        state <= ACCESS;

                end
                ACCESS: begin
                    if(PWRITE) begin

                        if(count < 4) begin

                            fifo[PADDR[1:0]] <= PWDATA;

                            wr_ptr <= wr_ptr + 1;
                            count  <= count + 1;

                            $display("WRITE ADDR = %0d DATA = %0d",
                                      PADDR, PWDATA);

                        end

                    end
                    else begin

                        if(count > 0) begin

                            PRDATA <= fifo[PADDR[1:0]];

                            rd_ptr <= rd_ptr + 1;
                            count  <= count - 1;

                            $display("READ ADDR = %0d DATA = %0d",
                                      PADDR,
                                      fifo[PADDR[1:0]]);

                        end

                    end

                    PREADY <= 1;

                    state <= IDLE;

                end

            endcase

        end

    end

     endmodule

    module tb;

    reg PCLK;
    reg PRESET;

    reg PSEL;
    reg PENABLE;
    reg PWRITE;

    reg [7:0] PADDR;
    reg [7:0] PWDATA;

    wire [7:0] PRDATA;
    wire PREADY;
    apb_slave_fifo dut (

        .PCLK(PCLK),
        .PRESET(PRESET),

        .PSEL(PSEL),
        .PENABLE(PENABLE),
        .PWRITE(PWRITE),

        .PADDR(PADDR),
        .PWDATA(PWDATA),

        .PRDATA(PRDATA),
        .PREADY(PREADY)
    );
    initial begin
        PCLK = 0;
        forever #5 PCLK = ~PCLK;
    end
    initial begin
        PRESET  = 1;

        PSEL    = 0;
        PENABLE = 0;
        PWRITE  = 0;

        PADDR   = 0;
        PWDATA  = 0;
        #10;
        PRESET = 0;

        // SETUP PHASE
        @(posedge PCLK);

        PSEL    = 1;
        PENABLE = 0;
        PWRITE  = 1;

        PADDR   = 8'd0;
        PWDATA  = 8'd19;

        // ACCESS PHASE
        @(posedge PCLK);

        PENABLE = 1;

        // END
        @(posedge PCLK);

        PSEL    = 0;
        PENABLE = 0;

        // SETUP PHASE
        @(posedge PCLK);

        PSEL    = 1;
        PENABLE = 0;
        PWRITE  = 1;

        PADDR   = 8'd1;
        PWDATA  = 8'd32;

        // ACCESS PHASE
        @(posedge PCLK);

        PENABLE = 1;

        // END
        @(posedge PCLK);

        PSEL    = 0;
        PENABLE = 0;

        // SETUP PHASE
        @(posedge PCLK);

        PSEL    = 1;
        PENABLE = 0;
        PWRITE  = 0;

        PADDR   = 8'd0;

        // ACCESS PHASE
        @(posedge PCLK);

        PENABLE = 1;

        // END
        @(posedge PCLK);

        PSEL    = 0;
        PENABLE = 0;

        // SETUP PHASE
        @(posedge PCLK);

        PSEL    = 1;
        PENABLE = 0;
        PWRITE  = 0;

        PADDR   = 8'd1;

        // ACCESS PHASE
        @(posedge PCLK);

        PENABLE = 1;

        // END
        @(posedge PCLK);

        PSEL    = 0;
        PENABLE = 0;
        #20;
        $finish;

    end

    endmodule

### Simulation

The design was simulated in Vivado and verified using waveform analysis. Proper APB timing behavior and FIFO functionality were observed successfully.
#### output:
<img width="1578" height="809" alt="image" src="https://github.com/user-attachments/assets/c0d9c788-d00a-40c8-8493-d0cafb2c2cd1" />


---

## Conclusion

The APB Slave with FIFO Memory was successfully designed and simulated using SystemVerilog in Vivado. The project helped in understanding APB protocol timing, FSM implementation, FIFO memory operation, and read/write data transfers.

The waveform results confirmed correct setup and access phase operations according to APB protocol standards. This project provided practical exposure to RTL design and digital communication protocols, which are important concepts in VLSI design and verification.
