Here is the translation of your exercise followed by a step-by-step solution.

---

## Translation

**Matrices and basic operations**

1.  For the matrices

    $$
    A=\begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} \quad \text{and} \quad B=\begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix}
    $$

    calculate

    * $A+B$
    * $A-B$
    * $2A$
    * $3B-2A$
    * $A\cdot B$
    * check if $A\cdot B = B\cdot A$.

---

## Step-by-Step Solution

Here are the given matrices:
$A=\begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix}$
$B=\begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix}$

### 1. Calculation of $A + B$
To add matrices, we add the corresponding elements:
$$
A+B = \begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} + \begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix} = \begin{pmatrix}1+0 & 2+(-1)\\ 3+2 & 4+1\end{pmatrix} = \begin{pmatrix}1 & 1\\ 5 & 5\end{pmatrix}
$$
**Answer: $A+B = \begin{pmatrix}1 & 1\\ 5 & 5\end{pmatrix}$**

### 2. Calculation of $A - B$
To subtract matrices, we subtract the corresponding elements:
$$
A-B = \begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} - \begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix} = \begin{pmatrix}1-0 & 2-(-1)\\ 3-2 & 4-1\end{pmatrix} = \begin{pmatrix}1 & 3\\ 1 & 3\end{pmatrix}
$$
**Answer: $A-B = \begin{pmatrix}1 & 3\\ 1 & 3\end{pmatrix}$**

### 3. Calculation of $2A$
To multiply a matrix by a scalar (a number), we multiply every element in the matrix by that number:
$$
2A = 2 \cdot \begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} = \begin{pmatrix}2\cdot 1 & 2\cdot 2\\ 2\cdot 3 & 2\cdot 4\end{pmatrix} = \begin{pmatrix}2 & 4\\ 6 & 8\end{pmatrix}
$$
**Answer: $2A = \begin{pmatrix}2 & 4\\ 6 & 8\end{pmatrix}$**

### 4. Calculation of $3B - 2A$
First, we'll calculate $3B$ and $2A$ (which we already have from the step above).
$$
3B = 3 \cdot \begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix} = \begin{pmatrix}3\cdot 0 & 3\cdot (-1)\\ 3\cdot 2 & 3\cdot 1\end{pmatrix} = \begin{pmatrix}0 & -3\\ 6 & 3\end{pmatrix}
$$
Now, we subtract $2A$ from $3B$:
$$
3B - 2A = \begin{pmatrix}0 & -3\\ 6 & 3\end{pmatrix} - \begin{pmatrix}2 & 4\\ 6 & 8\end{pmatrix} = \begin{pmatrix}0-2 & -3-4\\ 6-6 & 3-8\end{pmatrix} = \begin{pmatrix}-2 & -7\\ 0 & -5\end{pmatrix}
$$
**Answer: $3B-2A = \begin{pmatrix}-2 & -7\\ 0 & -5\end{pmatrix}$**

### 5. Calculation of $A \cdot B$
Matrix multiplication involves multiplying the rows of the first matrix by the columns of the second matrix.

$A\cdot B = \begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} \cdot \begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix}$

* **Element (1,1):** (Row 1 of A) $\cdot$ (Column 1 of B) = $(1 \cdot 0) + (2 \cdot 2) = 0 + 4 = 4$
* **Element (1,2):** (Row 1 of A) $\cdot$ (Column 2 of B) = $(1 \cdot -1) + (2 \cdot 1) = -1 + 2 = 1$
* **Element (2,1):** (Row 2 of A) $\cdot$ (Column 1 of B) = $(3 \cdot 0) + (4 \cdot 2) = 0 + 8 = 8$
* **Element (2,2):** (Row 2 of A) $\cdot$ (Column 2 of B) = $(3 \cdot -1) + (4 \cdot 1) = -3 + 4 = 1$

So, the resulting matrix is:
$$
A\cdot B = \begin{pmatrix}4 & 1\\ 8 & 1\end{pmatrix}
$$
**Answer: $A\cdot B = \begin{pmatrix}4 & 1\\ 8 & 1\end{pmatrix}$**


### 6. Check if $A \cdot B = B \cdot A$
We already have $A \cdot B$. Now we must calculate $B \cdot A$.

$B\cdot A = \begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix} \cdot \begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix}$

* **Element (1,1):** (Row 1 of B) $\cdot$ (Column 1 of A) = $(0 \cdot 1) + (-1 \cdot 3) = 0 - 3 = -3$
* **Element (1,2):** (Row 1 of B) $\cdot$ (Column 2 of A) = $(0 \cdot 2) + (-1 \cdot 4) = 0 - 4 = -4$
* **Element (2,1):** (Row 2 of B) $\cdot$ (Column 1 of A) = $(2 \cdot 1) + (1 \cdot 3) = 2 + 3 = 5$
* **Element (2,2):** (Row 2 of B) $\cdot$ (Column 2 of A) = $(2 \cdot 2) + (1 \cdot 4) = 4 + 4 = 8$

So, the resulting matrix is:
$$
B\cdot A = \begin{pmatrix}-3 & -4\\ 5 & 8\end{pmatrix}
$$

**Conclusion:**
By comparing the two results:
$A\cdot B = \begin{pmatrix}4 & 1\\ 8 & 1\end{pmatrix}$
$B\cdot A = \begin{pmatrix}-3 & -4\\ 5 & 8\end{pmatrix}$

We can see that **$A \cdot B \neq B \cdot A$**. (This shows that matrix multiplication is not commutative).


Here is the translation and step-by-step solution for the problem.

---

## Translation

$\star$ **Example of rotation encoding**

Calculate the product of the rotation matrix by an angle $\theta$ in 2D space:

$$
R(\theta) = \begin{pmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{pmatrix}
$$

Check that $R(\theta_1)R(\theta_2) = R(\theta_1 + \theta_2)$.

---

## Step-by-Step Solution

We need to calculate the product $R(\theta_1) \cdot R(\theta_2)$ and show that it equals the matrix $R(\theta_1 + \theta_2)$.

### 1. Write the product $R(\theta_1)R(\theta_2)$
First, let's write out the two matrices we need to multiply:
$$
R(\theta_1) = \begin{pmatrix}
\cos\theta_1 & -\sin\theta_1\\
\sin\theta_1 & \cos\theta_1
\end{pmatrix}
\quad \text{and} \quad
R(\theta_2) = \begin{pmatrix}
\cos\theta_2 & -\sin\theta_2\\
\sin\theta_2 & \cos\theta_2
\end{pmatrix}
$$
Now, we multiply them:
$$
R(\theta_1)R(\theta_2) = \begin{pmatrix}
\cos\theta_1 & -\sin\theta_1\\
\sin\theta_1 & \cos\theta_1
\end{pmatrix} \cdot \begin{pmatrix}
\cos\theta_2 & -\sin\theta_2\\
\sin\theta_2 & \cos\theta_2
\end{pmatrix}
$$

### 2. Perform matrix multiplication
We multiply the rows of the first matrix by the columns of the second matrix.

* **Element (1,1):**
    $(\cos\theta_1 \cdot \cos\theta_2) + (-\sin\theta_1 \cdot \sin\theta_2) = \cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2$

* **Element (1,2):**
    $(\cos\theta_1 \cdot -\sin\theta_2) + (-\sin\theta_1 \cdot \cos\theta_2) = -\cos\theta_1 \sin\theta_2 - \sin\theta_1 \cos\theta_2$

* **Element (2,1):**
    $(\sin\theta_1 \cdot \cos\theta_2) + (\cos\theta_1 \cdot \sin\theta_2) = \sin\theta_1 \cos\theta_2 + \cos\theta_1 \sin\theta_2$

* **Element (2,2):**
    $(\sin\theta_1 \cdot -\sin\theta_2) + (\cos\theta_1 \cdot \cos\theta_2) = \cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2$

This gives us the resulting matrix:
$$
R(\theta_1)R(\theta_2) = \begin{pmatrix}
\cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2 & -\cos\theta_1 \sin\theta_2 - \sin\theta_1 \cos\theta_2 \\
\sin\theta_1 \cos\theta_2 + \cos\theta_1 \sin\theta_2 & \cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2
\end{pmatrix}
$$

### 3. Apply trigonometric identities
We will use the **angle addition formulas** from trigonometry:
* $\cos(A + B) = \cos A \cos B - \sin A \sin B$
* $\sin(A + B) = \sin A \cos B + \cos A \sin B$

Let's apply these identities to each element of our resulting matrix:

* **Element (1,1):** $\cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2 = \cos(\theta_1 + \theta_2)$

* **Element (1,2):** $-\cos\theta_1 \sin\theta_2 - \sin\theta_1 \cos\theta_2 = -(\sin\theta_1 \cos\theta_2 + \cos\theta_1 \sin\theta_2) = -\sin(\theta_1 + \theta_2)$

* **Element (2,1):** $\sin\theta_1 \cos\theta_2 + \cos\theta_1 \sin\theta_2 = \sin(\theta_1 + \theta_2)$

* **Element (2,2):** $\cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2 = \cos(\theta_1 + \theta_2)$

### 4. Final Result
By substituting these identities back into the matrix, we get:
$$
R(\theta_1)R(\theta_2) = \begin{pmatrix}
\cos(\theta_1 + \theta_2) & -\sin(\theta_1 + \theta_2) \\
\sin(\theta_1 + \theta_2) & \cos(\theta_1 + \theta_2)
\end{pmatrix}
$$

### 5. Conclusion
By the definition of the rotation matrix $R(\theta)$, the matrix for an angle of $(\theta_1 + \theta_2)$ is:
$$
R(\theta_1 + \theta_2) = \begin{pmatrix}
\cos(\theta_1 + \theta_2) & -\sin(\theta_1 + \theta_2) \\
\sin(\theta_1 + \theta_2) & \cos(\theta_1 + \theta_2)
\end{pmatrix}
$$
Comparing our result from step 4 with this definition, we can see they are identical.

Therefore, we have proven that **$R(\theta_1)R(\theta_2) = R(\theta_1 + \theta_2)$**.

> **Note:** This result makes intuitive sense. Applying a rotation by an angle $\theta_2$ and then applying another rotation by an angle $\theta_1$ is geometrically the same as applying a single rotation by the combined angle $\theta_1 + \theta_2$.