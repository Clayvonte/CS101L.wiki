**Question:** The Caesar Cipher is an encryption/decryption method that shifts the alphabet. For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A. To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken. We need you to write a utility that Encodes and Decodes a Cipher.  

**Description:** The encrypt function looks at each letter in the given input, converts the respective letter into a number using ord(), and then does some math to figure out what the final number is, then converts the number back into a letter that was shifted however far the user set. The decrypt function does a similar thing, just the opposite direction and therefore some slightly different math. The get_input function contains the answer to whether the user wishes to encrypt, decrypt, or quit with numbers identifying each choice. The main function brings all of the functions together. The program will run forever until the user inputs something other than 1 or 2 into get_input.

**Screenshot:** ![Image 1](https://raw.githubusercontent.com/Clayvonte/CS101L/main/Assignment%206/Screenshot/Screen%20Shot%202021-10-14%20at%209.22.18%20AM.png)

[Source Code](https://raw.githubusercontent.com/Clayvonte/CS101L/main/Assignment%206/Source%20Code/Assignment%206.py)


