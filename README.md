# Ponnambalam-D-J-
Main  variance standard deviation Caluculator

import numpy as np

def calculate(list):
    if len(list) != 9:
        raise ValueError("List must contain nine numbers.")

    m = np.array(list).reshape(3, 3)
    funcs = {
        'mean': np.mean,
        'variance': np.var,
        'standard deviation': np.std,
        'max': np.max,
        'min': np.min,
        'sum': np.sum
    }

    return {name: [f(m, axis=0).tolist(), f(m, axis=1).tolist(), f(m).item()]
            for name, f in funcs.items()}
print(calculate([0,1,2,3,4,5,6,7,8]))
