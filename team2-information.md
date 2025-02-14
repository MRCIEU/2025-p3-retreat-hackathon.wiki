this is for information sharing for team 2 members.

Age group: <55, >=55.

Our working space is the folder, 2025-p3-retreat-hackathon, and our relative pathway is: 

read_csv("hackathon/team-projects/team2/heart_attack_south_africa.csv")

set.seed(1)

noise <- rnorm(n, mean = 0, sd = 10)  # Random noise

Blood_Pressure_Systolic <- 0.6 * Blood_Pressure_Diastolic + noise  # SBP depends on DBP + noise