

Create a .env file (adapt .env.example in this repository). Specifically, make sure that ADMIN_NAME and ADMIN_PASSWORD are valid (i.e., registered on the backend infrastructure), and add BASE_URL (address of the backend infrastructure) and assign a team name to TEAM_NAME.

Issue an authentication token and write it to the .env file with issue_token.py (AUTH_TOKEN will be added to .env).

python -m simulator.examples.issue_token

In case you have a valid authentication token available, you do not have to issue another one. However, you should make sure that it is included in the .env file.