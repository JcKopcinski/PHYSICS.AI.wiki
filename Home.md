# PHYSICS.AI

# 17-May-2024

A couple of things to work on:

## Justin

### Integrate warnings into your Q&A code. 

#### Easy stuff

  1. Grab the two files in the `ConstraintWarning` folder and place them in your working Python folder
 
  1. At the top of your Python code, do a `from constraintwarning import ConstraintWarning`

  1. Add a `label` key to each equation in your equation dictionary, so it looks like this:

```python
 equation_dict = {
            0: {
                    "text": "x = x0 + v0x dt + 1/2 ax dt^2", 
                    "vars": ["x", "x0", "v0x", "ax", "dt"],
                    "var_count": 5,
                    "label": "x"
                },


            1: {
                    "text": "vx = v0x + ax dt",
                    "vars": ["vx", "v0x", "ax", "dt"],
                    "var_count": 4,
                    "label": "vx",
            },

            2: {
                    "text": "dt = tf - ti",
                    "vars": ["dt", "tf", "ti"],
                    "var_count": 3,
                    "label": "dt"
            }
    }
```

(I found it easier to deal with equations in the code by a text-label instead of a number.)


#### A bit of a pickle (sorry about this)

I'm not sure how to handle this, but our "what is known" data structures have different key names. Mine (that is all integrated into my warning code) looks like this

```python
{'object_num': 1, 'eqn_num': 0, 'var_num': 1, 'seq_num': 2, 'var_name': 'x0', 'response': '0m'}
```

This means that for `object_num` 1, `equ_num` 0, `var_num` 1, `seq_num`: 2, we know variable `var_name` of `x0` to be `response` of 0m.

Could you 
   1. either modify your known structure to this format or 
   1. leave yours as is and write a short conversion function to map your knowns into my knowns (see code below).


#### How to use

If a user says "yes" to knowing something, do this before logging their known into your known structure

```python
# initiate a new `ConstraintWarning` object. You need to pass it
# your `knowns` structure, `objects` structure, the `object_num` under scrutiny and the textual name of
# the variable the user is claiming to know.
knowns_tb = some_conversion_function(knowns_jk)
warn = ConstraintWarning(knowns_tb,objects,object_num,var_name)

# let the warning logic run (it'll print its own messages, etc.)
ret = warn.warning_needed()

# if ret['action'] is anything but the word `reject`, then go ahead and accept
# the users known
if ret['action'] != 'reject':
   ...
   ...
   #Your code to accept something as being known
   ...
   ...
```

#### Integrating an LLM

If you want to integrate an LLM into warning messages, take a look at the [Grok API](https://developers.x.ai/python-sdk/grok/), which looks free and easy to use.

I think just pass it the string: `Rewrite this in narrative form XYZ`, where `XYZ` is whatever the physics solver warning code spits out.



### General

1. For a given equation in a given sequence: Suppose the equation has N free variables.  If the knowledge-base shows M of those N variables are known, and M=N-1, then automatically solve for the remaining variable, print a fun message about this being done (or discovered) and auto-insert the new known into the knowledge-based structure.

2. If the student knows $v_{x0}$ (in the context of $v=v_{0x}+a\Delta t$), be sure it gets logged as a known in all equations that $v_{x0}$ may appear in (in this case both $v=v_{0x}+a\Delta t$ and $x=x_0+v_{0x}\Delta t+\frac{1}{2}a\Delta t^2$).  $\Delta t$ for example appears in all equations.

## Tom
1. Integrate warning code with Justin's binary-string/Q&A code for testing on this end.

2. OR write up docs for Justin to integrate warning system into his code.

# 9-May-2024

Justin: moving along...

1. Pull the sequence number (i.e. the 4th number) from the binary string and include it verbatim into the `knowns` data structure, so `knowns` will look like:

```python
knowns = [
            {"object": 3, "equation": 2, "variable": 1, "seq_num": 5,"response": "the speed of the stone after it accelerated"},
            {"object": 5, "equation": 1, "variable": 2, "seq_num": 2,"response": "it says the the truck is initally at x=0"}
]
```


2. Calculate "fitness" of the binary string (see slides [here](https://github.com/JcKopcinski/PHYSICS.AI/blob/main/10may_justin.pdf)).

3. Add an `if` statement to your logic (between the prompt and `known.append(...)`) to be sure you're not asking about questions that have already been asked about.

4. I'll keep plugging away at the constraints and warnings bit with the hope I can give you a single function called `warn_them` (or something like that) that returns a `True` or `False` on if you should accept a "yes" answer from the student or not.

  
# 6-May-2024

Justin: I spend a bunch of time working on the constraints between variables that we discussed.  I keep running into an issue: we need to pull a 4th variable from the binary string.  Reminder: we're pulling 3 numbers from the binary string right now (object #, equation #, variable #)? I think We need to start pulling 4.  Why? It has to do with the physics equations.  In particular, the $\Delta t$. Here's an example:

Suppose a problem is about a car starting from rest. It accelerates for some $\Delta t$, coasts for some $\Delta t$, and then decelerates for still another $\Delta t$.  Each of these $\Delta t$'s are attached to their own sets of equations ( $x=x_0+v_0\Delta t+\frac{1}{2}a\Delta t^2$ and $v=v_0+a\Delta t$).  

With our current logic, once some $x$ is known about the object, we assume "it's known" and never ask about it again. But in actuality, the $x$ is made unique by some $\Delta t$ that it's attached to.  So really each of these $\Delta t$'s should be $\Delta t_1$ (accelerate), $\Delta t_2$ (coast) and $\Delta t_3$ (decelerate), and there could possibly be $3$ different $x=...$ and $v=...$ equations associated with each $\Delta t_n$.

In a nutshell, physics problems do tend be worded about sequences of things that can happen to an object, and in each sequence the $x=...$ and $v=...$ equations are different. Stated another way, every time the acceleration of an object changes, the object gets another set of $x=...$ and $v=...$ equations for that acceleration.

For now: So the subscript on the $\Delta t$, let's call it the "sequence" number is the 4th parameter we'll need to pull from the binary string. We can talk about it more on Thursday.




# 24-April-2024

## Notes on meeting

* Justin: keep working on code and getting the questions asked, as dictated by the binary string. It think it's all on the right track.

* Also: I was thinking about your function that explicitly asks about time information.  Try to base your code solely around the logic what the binary string tells you what question to ask, about what object, equation, and variable.  
  * In terms of your time interval function, see the equation data-structure below.  Certainly the binary string will eventually ask about variables in equation 2 (the `dt=t-t0` equation).

* It is possible that at some point, your code will run out of questions to ask.  This is when we'll run the optimizer through forward step, which will generate a new set of binary strings, a bit closer to the solution with a whole new (and more focused) question path.

## Storing objects (trucks, stones, etc.)
* On your data structure that keeps track of objects. I notices you have an empty list about 6 objects long, that looked like this in your terminal window:

```python
objects = [null,null,null,null,null]
```

It might be more robust to start with an empty list like this:

```objects = []```

As you ask about objects seen in a problem, you'll have an object number (from the binary string) (say `object_number`) and name (from the student, say `object_name`). You can add them like this (put the object number and name in a dictionary, then add it to the growing object list):

```python
objects.append({object_number: object_name})
```

So the `objects` list will contain `{number: name}` style dictionaries of objects. After a while it might look like this:

```python
objects = {3: "stone", 5: "truck", 1: "window"}
```

## Storing answers

* Think about a data structure to keep track of the student's answers.

* Stored answers should consist of 4 items
    1. The object number asked about
    1. The equation number asked about
    1. The variable in the equation asked about
    1. The student's response

* For storing answers, maybe a list of dictionaries will work.  The list can grow to store each answer. Each dictionary in the list is a given answer.  

* Suppose we call our list of knowns `knowns`. Initially it'll start empty like

```python
knowns = []
```

With each answer that comes in, we'll store the object #, equation #, variable # asked about, and the student's response. After a couple of questions, `knowns` might look like this:


```python
knowns = [
            {"object": 3, "equation": 2, "variable": 1, "response": "the speed of the stone after it accelerated"},
            {"object": 5, "equation": 1, "variable": 2, "response": "it says the the truck is initally at x=0"}
]
```

* Such a structure will also make it easy to scan for the purpose of avoiding asking the same questions again and again.  So if the binary string comes up with object=3, equation=2, and variable=1, we can avoid asking it, since an answer to this question is already in the `knowns` structure.

* This will also make it easy to check for the constraint warnings.

## Keeping numbers in range

If a number from the binary string is out of range, for example, it wants to ask about equation 7, but we only have 3 equations, you can do this

1. Ignore the request and just go on to the next one.

2. Suppose `equation_num` came right off of the binary string. Do a 

```python
equation_num = equation_num % max_equations
```

Here the `%` is the "modulus operator," which returns the remainder of the division of the two arguments, which here will always be a number between `0...max_equations`.

Assuming we have something like

```python
eqns = {
            0: {
                    "text": "x = x0 + v0 dt + 1/2 a dt^2", 
                    "vars": ["x", "x0", "v0", "a", "dt"],
                    "var_count": 5,
                },


            1: {
                    "text": "v = v0 + a dt",
                    "vars": ["v", "v0", "a", "dt"],
                    "var_count": 4
            },

            2: {
                    "text": "dt = t - t0",
                    "vars": ["t", "t0","dt"],
                    "var_count": 3
            }
}
```

we can say `max_equations = len(eqns)`

## Contraints

I'll keep working on the contraint warning logic and code in the file called `constraints.py.` Like I said, I'll give you a function like `warn()` that will return `False` if you should not accept a student's 'yes' answer to a question.
