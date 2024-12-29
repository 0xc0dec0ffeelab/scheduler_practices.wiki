Here are the main CPU scheduling algorithms used in operating systems:

### **1. First-Come, First-Served (FCFS)**
- Non-preemptive.
- Processes are scheduled in the order they arrive.
- Simple but may cause a "convoy effect" where long processes delay others.

### **2. Shortest Job Next (SJN) or Shortest Job First (SJF)**
- Non-preemptive.
- Selects the process with the shortest burst time.
- Minimizes average waiting time but requires knowledge of burst times.

### **3. Shortest Remaining Time First (SRTF)**
- Preemptive version of SJF.
- If a new process arrives with a shorter remaining time, it preempts the current process.

### **4. Round Robin (RR)**
- Preemptive.
- Each process gets a fixed time slice (quantum) in a cyclic order.
- Balances responsiveness and fairness.

### **5. Priority Scheduling**
- Can be preemptive or non-preemptive.
- Processes are scheduled based on priority; higher priority processes run first.
- Starvation can occur, but aging can mitigate this issue.

### **6. Multilevel Queue Scheduling**
- Non-preemptive.
- Divides processes into multiple queues based on priority or type (e.g., foreground, background).
- Each queue may have its own scheduling algorithm.

### **7. Multilevel Feedback Queue Scheduling**
- Preemptive.
- Similar to multilevel queue scheduling but allows processes to move between queues based on their behavior and execution.

### **8. Longest Job First (LJF)**
- Non-preemptive.
- Opposite of SJF; prioritizes processes with the longest burst time.

### **9. Longest Remaining Time First (LRTF)**
- Preemptive version of LJF.
- Prioritizes processes with the longest remaining burst time.

### **10. Highest Response Ratio Next (HRRN)**
- Non-preemptive.
- Calculates a response ratio for each process:  
  
![image](https://github.com/user-attachments/assets/1dcdf818-42d7-4a9d-a494-11dd0f7208f7) 
  
The process with the highest response ratio is selected.

### **11. Fair-Share Scheduling**
- Preemptive.
- Allocates CPU time based on user or group share policies rather than individual process priorities.

### **12. Lottery Scheduling**
- Preemptive or non-preemptive.
- Assigns tickets to processes, and the scheduler randomly selects a ticket to determine the next process.

### **13. Weighted Round Robin (WRR)**
- Preemptive.
- An extension of Round Robin with weights assigned to processes for proportional CPU time allocation.

### **14. Earliest Deadline First (EDF)**
- Preemptive.
- Used in real-time systems.
- Schedules tasks based on their deadlines; the task with the nearest deadline gets the CPU.

### **15. Rate-Monotonic Scheduling (RMS)**
- Preemptive.
- Used in real-time systems.
- Assigns fixed priorities based on the frequency of periodic tasks; shorter periods get higher priority.

### **16. Proportional Share Scheduling**
- Preemptive.
- Allocates CPU based on predefined shares for each process or user.

These algorithms are often tailored or combined in real-world systems to meet specific performance, fairness, or real-time requirements.