---
title: The Equation of the First Degree in x and y
license: CC BY-NC 4.0
tags: 
    - coordinate geometry
    - algebra
---
## The Equation of the First Degree in x and y

General equation of first degree:  
$$ax + by + c = 0 \tag{1}$$

Here,\
&emsp;
$a$, $b$, and $c$ are constants i.e arbitrary numbers, but they remain constant for a given equation.\
&emsp;
and, $x$ and $y$ are the variables i.e their values can vary even for a given equation. These are called the **solution** of $(1)$ if it equates $ax + by + c$ equal to $0$ when substituted.

Also,\
&emsp; **$a$** is called the *coefficient of $x$*, **$b$** is called the *coefficient of $y$*, and **$c$** is the constant which can be interpreted as *coefficient of $x^0 y^0$*.

### Does such an equation have a solution whatever be the coefficients?

Consider the following cases with respect to $(1)$:

&emsp;&emsp; **Case 1:** *When $a \neq 0$*\
&emsp;&emsp;&emsp; In this case, $(1)$ can be written as 
$$x = -\frac{by + c}{a}$$
&emsp;&emsp;&emsp; from this equation we can say that, $y$ is free to take any real value and it determines the value of $x$, so there are *infintely &emsp;&emsp;&emsp; many solutions to the equation*.

&emsp;&emsp; **Case 2:** *When $a = 0$*\
&emsp;&emsp;&emsp; In this case, $(1)$ can be written as 
$$y = - \frac{c}{b}$$
&emsp;&emsp;&emsp; thus when $a = 0$, we can have any value for $x$ and the value of $y$ will be fixed. Thus, $(1)$ has infinitely many solutions again.

&emsp;&emsp; **Case 3:** *When $b \neq 0$* \
&emsp;&emsp;&emsp; Like **Case 1**, the equation again has infinitely many solutions.


&emsp;&emsp; **Case 4:** *When $b = 0$* \
&emsp;&emsp;&emsp; Like **Case 2**, the equation again has infinitely many solutions.

&emsp;&emsp; **Case 5:** *When $a=0$ and $b = 0$ but $c \neq 0$* \
&emsp;&emsp;&emsp;When $a=0$ and $b=0$ is substituted into $(1)$, we get
$$c=0$$
&emsp;&emsp;&emsp;But, this cannot be true because we have already said that $c \neq 0$\
&emsp;&emsp;&emsp;&emsp;&emsp;This is called a **Degenerate Case** of the equation.

&emsp;&emsp;**Case 6:** *When $a=b=c=0$* \
&emsp;&emsp;&emsp;On substituting the values in $(1)$ we get
$$c=0$$
&emsp;&emsp;&emsp;This makes $(1)$ always true, and entire **x-y plane** becomes a solution for the equation.

This proof derives us a theorem,
> **Theorem 1:**\
> &emsp;&emsp;*An equation of first degree in two unknowns in which the value of at least one of them is not equal to 0 has an endless number of solutions.*

The above proof also gives us an important result:\
&emsp;&emsp;***The values of the coefficients are important as they fix one when another is chosen.$$***\
&emsp;&emsp;&emsp;&emsp;(refer to case 1 and 3 of the)

When we take values $x_1, y_1$ and try to find the equation which they are a solution of. This is an inverse of the proble if finding solutions of a given equation.

So, if $x_1, y_1$ were a solution of $(1)$, that equation would become:
$$ax_1 + by_1 + c=0 \tag{2}$$

If we solve $(2)$ for $c$, and substitute it in $(1)$, we get:
$$ax+by-ax1-by1=0 \tag{3}$$

&emsp;&emsp;We can say that c is a constant, because it depends on $x_1$ and $y_1$ and not on $x$ and $y$.

On re-arranging $(3)$, we get 
$$a(x - x_1) + b(y - y_1) = 0 \tag{4}$$

This equation $(4)$ has two possible solutions: $x=x_1$ and $y=y_1$, for all values of $a$ and $b$. And since it has two variables $x$ and $y$ left in it, we conclude that:

&emsp;&emsp;***One solution is not sufficient to 'determine' an equation of first degree.***\
&emsp;&emsp;&emsp;&emsp; **Determined Equation** is an equation whose *a*, *b* and *c* are fixed.

Now, if we have a second solution $x_2$, $y_2$, we an substitute them in $(4)$ to get:
$$a(x_2 - x_1) + b(y_2 - y_1) = 0 \tag{5}$$

$(5)$ also has two solutions: $x_2=x_1$ and $y_2=y_1$.

Let us assume that $x_2 \neq x_1$, and solve $(5)$ to get value of $a$ and substitute it back into $(4)$ we get:
$$b\left[-\frac{(y_2 - y_1)(x_2 - x_1)}{(x_2 - x_1)} + (y - y_1)\right] = 0 \tag{6}$$

$(6)$ can be true if $b=0$.\
&emsp;&emsp; But then $(5)$ becomes 
$$a(x_2-x_1)=0$$
&emsp;&emsp;&emsp;&emsp;And, this will be true only when $a=0$ since we have assumed that $x_2 \neq x_1$.

&emsp;&emsp;But, as per **Theorem 1**, both $a$ and $b$ cannot be $0$. So $b=0$ is not a solution of $(6)$ 

Since $b \neq 0$ and it is a common factor in equation $(6)$, we can divide it out from the equation to get
$$(y - y_1)=\frac{(y_2 - y_1)(x_2 - x_1)}{(x_2 - x_1)} \tag{7}$$

On solving $(7)$, we get
$$(y_2 - y_1)x - (x_2 - x_1)y + x_2 y_1 - x_1 y_2 = 0 \tag{8}$$

$(8)$ looks very similar to $(1)$ in the sense that\
&emsp;&emsp;$(y_2-y_1)$ is $a$, $(x_2-x_1)$ is $b$ and $(x_2 y_1 - x_1 y_2)$ is $c$.

In other words, the values of $a$, $b$, and $c$ all are fixed to four numbers, i.e. $x_1$,$y_1$ and $x_2$,$y_2$, and the equation is **Determined**.

&emsp;&emsp;***Any equation of first degree can be determined if we know it's two solutions.***

When we assume that $x_1=x_2$ in $(8)$, the equation becomes
$$(y_2-y_1)x + x_2y_1 - x_1y_2 =0$$
and, this can we written as
$$(y_2-y_1)(x-x_1)=0$$
So,  if we assume that $x_1=x_2$, we cannot also have $y_1=y_2$, which is precisely what **Theorem 1** says.

> **Theorem 2:**\
> &emsp;&emsp;*Equation $(8)$ is an equation of first degree in $x$ and $y$ which has two solutions $x_1$,$y_1$ and $x_2$,$y_2$*.
> If this equation has any **equivalent equation**, the solutions of both are same.

> **Theorem 3:**\
> &emsp;&emsp;*Although an equation of first degree in $x$ and $y$ has infinitely many solutions, it cannot be determined without two distinct solutions i.e two set of values of $x$ and $y$. ($x_1$,$y_1$ and $x_2$,$y_2$ in our case.)

### Equivalent Equations:
*Any solution of $ax+by+c =0$ is also a solution of $k(ax+by+c)=0$ and the reverse, which is any solution of $k(ax+by+c)=0$ is also a solution of $ax+by+c=0$.*\
&emsp;&emsp;&emsp; Here, $k$ is any constant except $0$.

By **Theorem 2**, we can say that both equations $ax+by+c=0$ and $k(ax+by+c)=0$ which differ only from a constant as a common factors are not *different* and are *dependent* on each other.\
&emsp;&emsp; Such equations are called **EQUIVALENT EQUATIONS**. 

This also gives us another important result:\
&emsp;*We can divide out a common factor or even change the sign of the equation, without affecting the solutions of the equations.*
 