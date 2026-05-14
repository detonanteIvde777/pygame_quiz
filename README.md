# pygame_quiz

programa en pygame paracrear una animacion censilla
	# vagon 1
	pygame.draw.rect(surface, AZUL, (x + 260, y + 10, 180, 70))
	pygame.draw.rect(surface, GRIS, (x + 268, y + 18, 40, 24))
	pygame.draw.rect(surface, GRIS, (x + 326, y + 18, 40, 24))
	pygame.draw.rect(surface, GRIS, (x + 384, y + 18, 40, 24))
	pygame.draw.rect(surface, GRIS, (x + 258, y + 74, 176, 12))

	# vagon 2
	pygame.draw.rect(surface, ROJO, (x + 460, y + 20, 160, 60))
	pygame.draw.rect(surface, AMARILLO, (x + 484, y + 34, 32, 24))
	pygame.draw.rect(surface, AMARILLO, (x + 532, y + 34, 32, 24))
	pygame.draw.rect(surface, GRIS, (x + 468, y + 78, 152, 12))

	# ruedas
	for wheel_x in (x + 40, x + 120, x + 220, x + 300, x + 360, x + 540, x + 600):
		pygame.draw.circle(surface, NEGRO, (wheel_x, y + 100), 20)
		pygame.draw.circle(surface, GRIS, (wheel_x, y + 100), 10)


def draw_scene(surface):
	surface.fill(CIELO)
	pygame.draw.rect(surface, PASTO, (0, 380, 800, 220))
	pygame.draw.rect(surface, GRIS, (0, 420, 800, 40))
	for line_x in range(0, 800, 40):
		pygame.draw.line(surface, AMARILLO, (line_x, 440), (line_x + 20, 440), 6)
	pygame.draw.line(surface, NEGRO, (0, 460), (800, 460), 6)
	pygame.draw.line(surface, NEGRO, (0, 470), (800, 470), 6)


def main():
	clock = pygame.time.Clock()
	train_x = 80
	running = True

	while running:
		for event in pygame.event.get():
			if event.type == pygame.QUIT:
				running = False

		train_x += 1
		if train_x > 900:
			train_x = -260

		draw_scene(screen)
		draw_train(screen, train_x, 280)
		pygame.display.flip()
		clock.tick(60)

	pygame.quit()
	sys.exit()


if __name__ == "__main__":
	main()