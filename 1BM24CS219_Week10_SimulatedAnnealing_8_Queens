import randomUSN_Week10_SimulatedAnnealing_8_Queens
import math

N = 8


# Calculate the number of attacking queen pairs
def conflicts(board):
    count = 0

    for i in range(N):
        for j in range(i + 1, N):
            if board[i] == board[j] or \
               abs(board[i] - board[j]) == abs(i - j):
                count += 1

    return count


def simulated_annealing():

    for attempt in range(100):

        board = random.sample(range(N), N)
        temperature = 100

        while temperature > 0.001:

            current_cost = conflicts(board)

            if current_cost == 0:
                return board

            new_board = board.copy()

            # Swap two randomly selected queens
            i, j = random.sample(range(N), 2)
            new_board[i], new_board[j] = new_board[j], new_board[i]

            new_cost = conflicts(new_board)

            delta = new_cost - current_cost

            # Accept better or occasionally worse solutions
            if delta <= 0 or \
               random.random() < math.exp(-delta / temperature):
                board = new_board

            # Reduce temperature
            temperature = temperature * 0.99

        if conflicts(board) == 0:
            return board

    return None


solution = simulated_annealing()

if solution is not None:
    print("Solution:", solution)
    print("Number of conflicts:", conflicts(solution))

    print("\nChess Board:")

    for i in range(N):
        for j in range(N):
            if solution[i] == j:
                print("Q", end=" ")
            else:
                print(".", end=" ")
        print()

else:
    print("No solution found")
