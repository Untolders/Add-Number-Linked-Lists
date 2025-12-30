You are given the head of two singly linked lists head1 and head2 representing two non-negative integers. You have to return the head of the linked list representing the sum of these two numbers.

Note: There can be leading zeros in the input lists, but there should not be any leading zeros in the output list.

Examples:
```
Input: 
    
Output:  1 -> 1 -> 2 -> 2
Explanation: Given numbers are 123 and 999. There sum is 1122.
    ```
```
Input: 
    
Output: 7 -> 0 
Explanation: Given numbers are 63 and 7. There sum is 70.
    ```
Constraints:
1 ≤ Number of nodes in head1, head2 ≤ 105
0 ≤ node->data ≤ 9

```cpp
/*
class Node {
  public:
    int data;
    Node* next;
    Node(int x) {
        data = x;
        next = NULL;
    }
};
*/

class Solution {
  public:
    Node* addTwoLists(Node* head1, Node* head2) {
         vector<int>a, b;
        
        while (head1) {
            a.push_back(head1->data);
            head1 = head1->next;
        }
        while (head2) {
            b.push_back(head2->data);
            head2 = head2->next;
        }
        
        int i = a.size() -  1;
        int j = b.size() - 1;
        int carry = 0;

        Node* result =NULL;

       
        while (i >= 0||j >= 0 ||carry) {
            int sum = carry;
            if (i >= 0) sum += a[i--];
            if (j >= 0) sum += b[j--];

            carry = sum /10;
            int digit = sum % 10;


            Node* newNode = new Node(digit);
            newNode->next = result;
            result = newNode;
        }

       
        while (result && result->data == 0 && result->next) {
            result = result->next;
        }

        return result;
    }
};

```
