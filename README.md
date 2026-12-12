# ft232h-wrapper
SystemVerilog soft IP for the FT232H in synchronous FIFO mode, designed for max speed transmission.

## FIFO Mailbox

The first design challenge in this is to design a FIFO mailbox for two asynchronous clocks. The goal is to do no research and try and design my own solution with the background knowledge I have. This background knowledge is knowledge of the producer-consumer problem from an OS class, and the basics of clock domain crossing.

