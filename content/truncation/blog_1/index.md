---
title: Truncation Number
---

I have example:

-   int x = 53191;

-   short sx = (short) x;

I assumed the output would remain 53191 after casting from int to short. But that was a total misconception.

I finally found out why, it’s because of truncation.

What is truncation?

I’ve got the basic idea: The CPU truncates the high-order bits, then interprets the result based on the MSB.

Go back problem able x = 53191;

I will convert the decimal value 53191 to Hex by going through its binary representation. 

1 Hex = 4 bit

53191 = 0x0000CFC7

int = 4byte = 32 bit

casting short = 2  byte = 16 bit

Think of it like this a large box cannot fit into a tiny box, right?

When fitting a large box into a tiny one, the CPU truncates it. But is the original value preserved?

Why does the runtime output flip from positive to negative? Applying the formula:

{{< figure src="image1.png" 
class="my-custom-class" width="100%" >}} <br>

x = 53191

2^k = destination = s^16 = 65536


{{< figure src="image2.png" 
class="my-custom-class" width="100%" >}} <br>

Decimal → Binary


{{< figure src="image3.png" 
class="my-custom-class" width="100%" >}} <br>

Binary → Hex


{{< figure src="image4.png" 
class="my-custom-class" width="100%" >}} <br>


Hex → Binary 32bit → 16, CPU truncate 16 hign-order bit, we’ve got:

{{< figure src="image5.png" 
class="my-custom-class" width="100%" >}} <br>

The CPU detects that the MSB is 1. Based on this sign bit, the CPU uses Two's Complement logic to interpret the value.


I used the formula B2Tw: 

{{< figure src="image6.png" 
class="my-custom-class" width="100%" >}} <br>



---

**Additionally**, we saw that after **casting**, a positive value **flipped** into a negative one. I believe this could lead to **security vulnerabilities** like **buffer overflow bypasses**.

This is how I understand truncation. Therefore, when I write code, I must be extremely cautious with type casting.