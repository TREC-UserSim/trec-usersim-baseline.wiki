**Setup for local development.**  
1. Create and start the backend infrastructure by following the instruction in the repository: https://github.com/TREC-UserSim/trec-usersim-infra

2. Create virtual environment and install the required packages for this repository in `simulator/requirements.txt`

3. Create a `.env` file (adapt `.env.example` in this repository). Specifically, make sure that `ADMIN_NAME` and `ADMIN_PASSWORD` are valid (i.e., registered on the backend infrastructure), and add `BASE_URL` (address of the backend infrastructure) and assign a team name to `TEAM_NAME`.
 
4. Issue an authentication token and write it to the `.env` file with `issue_token.py` (`AUTH_TOKEN` will be added to `.env`). 
```
python -m simulator.examples.issue_token
```
In case you have a valid authentication token available, you do not have to issue another one. However, you should make sure that it is included in the `.env` file.