Expectation:

I expected binary search to be more time efficient than skip list even though they both have the same average runtime (O(log n)). Due to the fact that the skip list uses randomness to organize its nodes to maintain efficiency which means the runtime also depends on the randomized level picks. On the other hand, binary search doesn't use randomness in its algorithm, but it does require the input list to be sorted. So, I expected binary search (more consistent) to be more time efficient than skip list.

From the graph, we can see that the overall red line(skip list runs) takes more time than blue line(binary search runs). This corresponds to my expectation.

Reasons for performance difference:

For skip list, it uses randomness to organize to its nodes. Each node in a skip list has a "level", which determines the forward pointer. The levels are chosen as randommly to maintain the efficiency.

For binary search, it requires the data to be sorted in order to perform the algorithm. If the data is not sorted, binary search doesn't work. While skip list doesn't need data to be sorted.

Another reason for performance difference:

Binary search is faster because it operates on a contiguous array in memory, which benefits from better memory management & usage. In contrast, skip lists use pointers and linked lists, which lead to more memory access overhead and slower traversal despite having similar asymptotic runtime.

AI Tool Reflection (ChatGPT):

In this assignment, I used AI tool to help me create a skip list function and binary search function for this section. However, there were some problems while creating the functions. The AI gave me code that ends up in an error where I would have to end up fixing the code, or sometimes I would ask the AI about the error and ask it to guide me on how to fix the error. Once done, I did the simulations, the randomly generated number, the time efficiency function, and the plot by myself. In addition, throughout the coding process, in any parts that I used AI, I would always study about the code and manually comment each section myself. I did this to understand deeper about the code and the behavior of the algorithm for both skip list and binary search.

Apart from coding, I used the AI tool to teach me about the concepts in this assignment. I didn't know much about skip list algorithm and I wanted to know about how it worked, why does it have probabilistic behavior, and what is the runtime expectation of it. To answer these questions, I asked the AI tool to explain the concepts of skip list to me which made me understand more about the topic. I did so by conversating with the AI and asking questions that needed clarification on their explanation. As for the binary search, I'm quite familiar with the concepts, but I still used the AI tool just to make sure I understood the concept correctly before I implement or answer any of the homework questions.
