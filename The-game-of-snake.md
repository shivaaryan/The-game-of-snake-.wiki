Welcome to the The-game-of-snake- wiki!
Aapka code ek baar phir se aadhe mein cut ho gaya hai. snake_pos ke update ke baad wali if snake_dir == 'DOWN': condition ke baad poora snake_pos[1] += 10 likha nahi gaya.

Main aapko neeche complete and working version deta hoon jo aapke base code par hi hai, taaki koi part chhute nahi:


---

✅ Complete Snake Game – Saamp aur Chashma

import pygame
import random
import sys

# Initialize pygame
pygame.init()

# Screen size
WIDTH, HEIGHT = 600, 400
win = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Saamp aur Chashma - Apple Wala Game")

# Colors
WHITE = (255, 255, 255)
GREEN = (0, 255, 0)
RED   = (255, 0, 0)
BLACK = (0, 0, 0)

# Snake settings
snake_pos = [100, 50]
snake_body = [[100, 50], [90, 50], [80, 50]]
snake_dir = 'RIGHT'
change_to = snake_dir
speed = 15

# Apple
apple_pos = [random.randrange(1, (WIDTH // 10)) * 10,
             random.randrange(1, (HEIGHT // 10)) * 10]
apple_spawn = True

# Clock
clock = pygame.time.Clock()

# Font
font = pygame.font.SysFont('Arial

