# A high-security tool that hides secret messages inside image pixels using Bit-Manipulation.
import cv2
import numpy as np

def hide_message(image_path, secret_msg, output_path):
    img = cv2.imread(image_path)
    secret_msg += "####"  # Delimiter
    binary_msg = ''.join(format(ord(i), '08b') for i in secret_msg)
    
    data_index = 0
    for values in img:
        for pixel in values:
            for i in range(3): # RGB channels
                if data_index < len(binary_msg):
                    pixel[i] = int(format(pixel[i], '08b')[:-1] + binary_msg[data_index], 2)
                    data_index += 1
    
    cv2.imwrite(output_path, img)
    print("👻 Message hidden inside the pixels successfully.")

def reveal_message(image_path):
    img = cv2.imread(image_path)
    binary_msg = ""
    for values in img:
        for pixel in values:
            for i in range(3):
                binary_msg += format(pixel[i], '08b')[-1]
    
    all_bytes = [binary_msg[i:i+8] for i in range(0, len(binary_msg), 8)]
    decoded_msg = "".join(chr(int(byte, 2)) for byte in all_bytes)
    return decoded_msg.split("####")[0]

# Usage: hide_message("input.png", "Secret AI Key: 1234", "ghost.png")
# print(reveal_message("ghost.png"))
