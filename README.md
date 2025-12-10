# Municipal Services Application – Task 3

## Links
- **GitHub Repository:** [ST10275135_MUNICIPALSERVICE-APP](https://github.com/VCCT-PROG7312-2025-G1/ST10275135_MUNICIPALSERVICE-APP)  
- **Demo Video:** [Watch Demo](https://studio.youtube.com/video/54SkerS9ESw/edit)  

---

### 1. Introduction
The **Service Request Status** feature is a core component of the Municipal Services Application. It enables users to:

- Track service requests submitted to the municipality  
- Search for specific requests using a unique identifier  
- View dependency relationships between requests (e.g., Request B cannot start until Request A is complete)  

To support these operations efficiently, the system integrates advanced data structures such as:

- **Binary Search Trees (BST)**  
- **AVL Trees**  
- **Min-Heaps**  
- **Graphs**  

Supporting structures include **Linked Lists**, **Queues**, **Stacks**, and **Sets**. These structures were chosen for their ability to handle large datasets while providing fast retrieval, organized storage, and intuitive navigation.

This README explains how to compile and run the system, followed by a detailed breakdown of the implemented data structures, their purpose, and efficiency benefits.

---

### 2. How to Compile and Run the Application

#### Prerequisites
- Visual Studio 2022 or later  
- .NET SDK matching the project’s framework version  

#### Steps
1. **Open the Solution**  
   - Navigate to the project folder  
   - Double-click the `.sln` file to open in Visual Studio  

2. **Build the Solution**  
   - Press `Ctrl + Shift + B`  
   - Visual Studio will compile all projects and check for errors  

3. **Run the Application**  
   - Press `F5` to run with debugging  
   - Press `Ctrl + F5` to run without debugging  

4. **Using the Service Request Status Feature**  
   - From the main menu, select **Service Request Status**  
   - Use **Search by ID** to locate a specific request  
   - Select any request and click **Show Dependencies** to view linked requests  
   - Click **Refresh** to reload updated data  

---

### 3. Implemented Data Structures

#### 3.1 Binary Search Tree (BST)
**Purpose:**  
Stores and retrieves service requests by unique request ID (e.g., REQ001, REQ045).  

**Why a BST?**  
- Fast searching: O(log n) on average  
- Structured storage: Left child < parent < right child  
- Intuitive traversal options  

**Efficiency:**  
- Quickly narrows the search area instead of scanning all requests (O(n))  
- Explores only one path from root → leaf  

**Example:**  
When searching for `REQ002`, the BST performs comparisons until the request is found, ensuring instant lookups even with hundreds of requests.

---

#### 3.2 AVL Tree (Self-Balancing BST)
**Purpose:**  
Stores requests sorted by submission date or status.  

**Why an AVL Tree?**  
- Prevents unbalanced trees that slow down operations  
- Automatically rotates to maintain balance  

**Efficiency:**  
- Guarantees O(log n) performance for insert, delete, and search  
- Perfect for chronological reports or sorted lists  

**Example in App:**  
Requests added in order: REQ010, REQ003, REQ100, REQ050  
- AVL rotates to stay balanced  
- Sorted output is instantaneous  

---

#### 3.3 Min-Heap
**Purpose:**  
Manages priority-based sorting:  
- Oldest requests first  
- Highest-priority issues first  

**Why a Heap?**  
- Extract-Min: O(1)  
- Insert: O(log n)  

**Efficiency:**  
- No need to re-sort every refresh  
- Oldest requests are always accessible  

**Example:**  
Show Oldest Pending Requests:  
1. REQ001 (oldest)  
2. REQ003  
3. REQ005  

---

#### 3.4 Graph (Adjacency List / Matrix)
**Purpose:**  
Represents dependencies between service requests.  

**Why a Graph?**  
- Dependencies form connections, not linear lists  
- Can represent parent → child requests, parallel dependencies, and chains of related work  

**Efficiency:**  
- Depth-First Search (DFS) efficiently traces dependency chains  
- Detects cycles  
- Visualizes connected requests  

**Example:**  
User selects `REQ005` → Show Dependencies:  
- DFS explores connected nodes  
- Output: `REQ005 → REQ003 → REQ001`  

---

#### 3.5 Supporting Data Structures
- **Linked List:** Efficient insertion at beginning/end, stores recently completed requests  
- **Queue:** Processes requests in order received (FIFO), useful for background sync  
- **Stack:** Supports DFS traversal and undo-like operations  
- **Set:** Prevents duplicates when tracking dependencies  

---

#### 3.6 Optional Advanced Structures (Not Implemented)
- **Red-Black Tree:** Relaxed self-balancing tree for very large datasets  
- **Minimum Spanning Tree (MST):** Could optimize weighted dependencies  

---

### 4. Conclusion
The Service Request Status feature is built with efficient data structures to provide:

- Fast searching (BST for ID lookup)  
- Chronological sorting (AVL Tree)  
- Priority management (Min-Heap)  
- Relationship tracking (Graph)  

This ensures the application remains responsive, scalable, and capable of handling real-world municipal service workflows efficiently.

---

