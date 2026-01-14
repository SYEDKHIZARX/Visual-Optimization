# Visual-Optimization
Code 

import os
import random
from PIL import Image, ImageDraw, ImageFont


class Space:
    def __init__(self, height, width, num_hospitals):
        self.height = height
        self.width = width
        self.num_hospitals = num_hospitals
        self.houses = set()
        self.hospitals = set()

        self.assets_root = self._detect_assets_root()

        self.house_path = os.path.join(self.assets_root, "House.png")
        self.hospital_path = os.path.join(self.assets_root, "Hospital.png")
        self.font_path = os.path.join(self.assets_root, "OpenSans-Regular.ttf")

    def _detect_assets_root(self):
        """
        Detect where assets are located.
        Priority:
        1) /mnt/data (your uploaded environment)
        2) current folder
        """
        if os.path.exists("/mnt/data/House.png") and os.path.exists("/mnt/data/Hospital.png"):
            return "/mnt/data"

        if os.path.exists("House.png") and os.path.exists("Hospital.png"):
            return "."

        # fallback
        return "/mnt/data"

    def add_house(self, row, col):
        self.houses.add((row, col))

    def available_spaces(self):
        candidates = {
            (r, c)
            for r in range(self.height)
            for c in range(self.width)
        }
        return candidates - self.houses - self.hospitals

    def get_cost(self, hospitals):
        cost = 0
        for house in self.houses:
            cost += min(
                abs(house[0] - h[0]) + abs(house[1] - h[1])
                for h in hospitals
            )
        return cost

    def get_neighbors(self, row, col):
        candidates = [(row - 1, col), (row + 1, col), (row, col - 1), (row, col + 1)]
        neighbors = []
        for r, c in candidates:
            if 0 <= r < self.height and 0 <= c < self.width:
                if (r, c) in self.houses or (r, c) in self.hospitals:
                    continue
                neighbors.append((r, c))
        return neighbors

    def hill_climb(self, maximum=200, image_prefix=None, log=False):
        """
        Strict hill climbing:
        - ONLY move if cost strictly decreases
        - prevents plateau wandering (600+ steps)
        """
        steps = 0

        # Random initial hospitals
        self.hospitals = set()
        for _ in range(self.num_hospitals):
            self.hospitals.add(random.choice(list(self.available_spaces())))

        if log:
            print("Initial cost:", self.get_cost(self.hospitals))

        if image_prefix:
            self.output_image(f"{image_prefix}{steps:03}.png")

        while steps < maximum:
            steps += 1

            current_cost = self.get_cost(self.hospitals)
            best_neighbors = []
            best_cost = current_cost

            for hospital in self.hospitals:
                for replacement in self.get_neighbors(*hospital):
                    neighbor = self.hospitals.copy()
                    neighbor.remove(hospital)
                    neighbor.add(replacement)

                    cost = self.get_cost(neighbor)

                    # STRICT improvement only
                    if cost < best_cost:
                        best_cost = cost
                        best_neighbors = [neighbor]
                    elif cost == best_cost and cost < current_cost:
                        best_neighbors.append(neighbor)

            # If no strictly better move exists, stop
            if not best_neighbors:
                if log:
                    print(f"Stopped (local minimum). Steps: {steps-1}, Final cost: {current_cost}")
                return self.hospitals, steps - 1

            self.hospitals = random.choice(best_neighbors)

            if log:
                print(f"Step {steps}, cost {best_cost}")

            if image_prefix:
                self.output_image(f"{image_prefix}{steps:03}.png")

        if log:
            print(f"Reached maximum steps ({maximum}). Final cost: {self.get_cost(self.hospitals)}")
        return self.hospitals, steps

    def output_image(self, filename):
        cell_size = 100
        cell_border = 2
        cost_height = 60
        padding = 10

        img = Image.new(
            "RGBA",
            (self.width * cell_size, self.height * cell_size + cost_height),
            "white"
        )
        draw = ImageDraw.Draw(img)

        # ✅ FIXED: Proper if/else indentation + always resize
        house_img = Image.open(self.house_path).resize((cell_size, cell_size))
        hospital_img = Image.open(self.hospital_path).resize((cell_size, cell_size))
        font = ImageFont.truetype(self.font_path, 30)

        for r in range(self.height):
            for c in range(self.width):
                rect = [
                    (c * cell_size + cell_border, r * cell_size + cell_border),
                    ((c + 1) * cell_size - cell_border, (r + 1) * cell_size - cell_border)
                ]
                draw.rectangle(rect, fill="black")

                if (r, c) in self.houses:
                    img.paste(house_img, rect[0], house_img)
                if (r, c) in self.hospitals:
                    img.paste(hospital_img, rect[0], hospital_img)

        draw.rectangle(
            (0, self.height * cell_size, self.width * cell_size, self.height * cell_size + cost_height),
            fill="black"
        )
        draw.text(
            (padding, self.height * cell_size + 10),
            f"Cost: {self.get_cost(self.hospitals)}",
            fill="white",
            font=font
        )

        img.save(filename)


# ------------------- RUN ------------------- #
s = Space(height=10, width=20, num_hospitals=3)

for _ in range(15):
    s.add_house(random.randrange(s.height), random.randrange(s.width))

hospitals, steps = s.hill_climb(maximum=200, image_prefix="hospitals_", log=True)
print("Final hospitals:", hospitals)
print("Total steps executed:", steps)
