```python
import numpy as np
def apply_gaussian_noise(sensor_value, mean=0, std_dev=0.1):
    noise = np.random.normal(mean, std_dev)
    return sensor_value + noise
```

```python
# 현재 rotation 얻음 (topic으로 바로 얻음)
wheel_rotation = data.position[0]

# 얻은 rotation에 noise 추가
noise_wheel_rotation = apply_gaussian_noise(wheel_rotation)

# 나는 1s 동안 rotation의 delta값을 봤었음
# 1s 전의 데이터와의 차이를 계산해 noise가 추가된 현재 rotation의 변화량을 얻어냄
noise_cur_rotation = round(noise_wheel_rotation - noise_initial_encoder_reading,
3)
noise_initial_encoder_reading = noise_wheel_rotation
```