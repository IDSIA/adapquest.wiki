# Adaptive engine

The adaptive engine applied to a survey can be explained with the following pseudo-code:

```python
# given a survey s
s := survey()
# and a user u
u := user()

while not s.stop():
    q = s.next_question()
    a = u.answer(q)
    s.check(a)
```

What the tool models is the `s := survey()` part of the code. The `u := user()` is supposed to be a human or an algorithm that can generate answers to given question.

The survey need 3 functions:

- a `stop()` condition that will halt the survey when met;
- a `check(a: answer)` function to register the answer received; and
- a `next_question()` function that will find the optimal next question.

What we can configure in the `Survey` object is practically everything that controls these three functions.



# Survey configuration

The configuration of the survey can be done in multiple ways:

- via database by pre-filling the remote database with everything needed;
- via code by using, in Java, the `Exchange` library with the [[Remote API Key]]; or
- by putting a JSON for each survey in a folder called `/data` in the work directory of the backend.

While the first two ways are explained within the code Javadoc, here we will expain how to build a compatible JSON file.