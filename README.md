# Quotex-Signal-Pro
Quotex Signal Pro Android App

import time
import random

print("QUOTEX SIGNAL PRO")
print("-------------------")

while True:
    signal = random.choice(["CALL", "PUT"])
    confidence = random.randint(60, 85)

    print("Signal:", signal)
    print("Confidence:", str(confidence) + "%")
    print("Wait 60 seconds...")
    print("-------------------")

    time.sleep(60)
    
