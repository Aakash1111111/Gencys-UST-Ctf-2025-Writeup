###### SILENT SENTINEL
In the year 2035 , an advanced AI defense system named sentinel was targeted by unknown cyber attackers. 
During the breach, a critical transmission was left corrupted. Only a small debug snippet(abc12) survived. 
While the rest of the data became scrambled. 
Analyst believe that this snippet is the key to reconstructing the original message .
However , most attempts produce decoys that look convincing. Only one reconstruction will reveal the true hidden message.
Given file: Encrypted_data.txt

###### Intro
Its an Xor challenge where the key has to be extended to the cuiphertext length(15bits) to get the flag. The extended key "abc12xyz89abc12" xored with encrypted_data will get the flag.

###### Solve
After reading challenge description, I found that we need to perform xor decoding to the data to get the flag. The problem is that we only have a 5 bit key for a 15bit ciphertext. Therefore we need to extend the key to the size of the ciphertext and perform xor to get the flag.

After trying different key combinations xored with the ciphertext and getting exhausted , I tried my last combination of key"abc12xyz89abc12" xored with the ciphertext to get the flag.

USTCtf{De_flag}
