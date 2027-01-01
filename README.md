# IRPO_improvements
Reinforcement Learning code repository containing demo code, results, and improved version

This code is from the paper https://arxiv.org/pdf/2601.21391 with the GitHub repository: https://github.com/Mgineer117/IRPO.git
Our code uses the requirements.txt file and the rest of the code provided from that repo and the copyright belongs to them. It is licenced under the MIT licence, so we are able to use it for this purpose.


Commands:
Activate env: 	cd IRPO
		conda activate irpo

Run demo: python main.py --env fetchreach --allo-mode online --eval-envs 5 --timesteps 5_000_000
Change seed in main.py code

View outputs: In IRPO folder, run-
tensorboard --logdir runs/fetchreach/online/<seed-no. e.g. 0>/tensorboard --port 6006

Example:
tensorboard --logdir runs/fetchreach/online/0/tensorboard --port 6006
