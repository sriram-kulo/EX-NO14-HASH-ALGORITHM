# EX-NO14-HASH-ALGORITHM

## AIM:
To implement HASH ALGORITHM

## ALGORITHM:

1. Hash Algorithm is used to convert input data (message) into a fixed-size string, typically a hash value, which uniquely represents the original data.

2. Initialization:
   - Choose a hash function \( H \) (e.g., SHA-256, MD5, etc.).
   - The message \( M \) to be hashed is input.

3. Message Preprocessing:
   - Break the message \( M \) into fixed-size blocks. If necessary, pad the message to make it compatible with the block size required by the hash function.
   - For example, in SHA-256, the message is padded to ensure that its length is a multiple of 512 bits.

4. Hash Calculation:
   - Process the message block by block, applying the hash function \( H \) iteratively to produce an intermediate hash value.
   - For SHA-256, each block is processed through a series of logical operations, bitwise manipulations, and modular additions.

5. Output:
   - After all blocks are processed, the final hash value (digest) is produced, which is a fixed-size output (e.g., 256-bit for SHA-256).
   - The resulting hash is unique to the input message, meaning even a small change in the message will result in a completely different hash.

6. Security: The strength of the hash algorithm lies in its collision resistance, ensuring that it is computationally infeasible to find two different messages that produce the same hash value.


## Program:
```
#include <openssl/evp.h>
#include <stdio.h>
#include <string.h>

#define MESSAGE_BUFFER_SIZE 4096

static int read_message(char *message, size_t size)
{
	size_t length;
	int ch;

	printf("Enter message: ");
	fflush(stdout);
	if (!fgets(message, (int)size, stdin))
		return 0;

	length = strlen(message);
	if (length > 0 && message[length - 1] == '\n') {
		message[--length] = '\0';
		if (length > 0 && message[length - 1] == '\r')
			message[--length] = '\0';
		return 1;
	}
	if (feof(stdin))
		return 1;

	while ((ch = getchar()) != '\n' && ch != EOF)
		;
	return 0;
}

int main(void)
{
	char message[MESSAGE_BUFFER_SIZE];
	unsigned char digest[EVP_MAX_MD_SIZE];
	unsigned int digest_length = 0;

	if (!read_message(message, sizeof message)) {
		fprintf(stderr, "Could not read message or input was too long.\n");
		return 1;
	}

	if (!EVP_Digest(message, strlen(message), digest, &digest_length,
					EVP_sha256(), NULL) ||
		digest_length != 32) {
		fprintf(stderr, "SHA-256 computation failed.\n");
		return 1;
	}

	printf("SHA-256 digest: ");
	for (unsigned int i = 0; i < digest_length; ++i)
		printf("%02x", (unsigned int)digest[i]);
	putchar('\n');
	return 0;
}
```
## Output:
<img width="608" height="119" alt="image" src="https://github.com/user-attachments/assets/9f3d33c4-c1d9-4b29-8b4d-29658eb1d37b" />

## Result:
The program is executed successfully.
