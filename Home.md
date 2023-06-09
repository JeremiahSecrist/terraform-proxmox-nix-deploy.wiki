Welcome aboard!
This project is a CI - CD independent system for deploying servers based on nix! It is meant to be a functional template that others can draw inspiration from. This project was designed with a few intentional limitations in mind.

## Limitations

### Low infrastructure overhead
Often times, Full CI CD still requires higher usage that aren't initially anticipated. This ranges from server cost, vendor lock in, SaaS solutions, etc. Not only that, the complexity of the project might scale out of one's own control. As such, this project aims to keep lower usage on all fronts.

### No Vendor Lock in
Software solutions are amazing at saving us time and money when used correctly. However, vendor lock in can become a serious down the line. This is not to say using company based solutions is a bad idea (quite the contrast). It is more to say that choices should be designed to make migration easy in the future. This is a major reason that this project is built using nix as the backend. It allows this project's CI CD work to be mostly independent of the provider it resides on. 

### Extensible
By using nix, this project is enabled to be extended in many ways in the future I might not be able to see now. 