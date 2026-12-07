# Peer Penetration Tests

Me: Spencer Zaugg

Partner: Thomas Jones

## Self attacks

I automated my attacks using a `.sh` file. I can direct it at any server.

### My self attacks

#### Attack 1: Default Admin

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Security Misconfiguration |
| Severity | 3 |
| Description | Uses the default admin password to access the administrator account |
| Images | ![Default Admin](./images/selfAttackDefaultAdmin.png) `.sh` code for my attack with the proof that it passed |
| Corrections | Changed the administrator password |

#### Attack 2: Free Pizza

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Insecure Design |
| Severity | 3 |
| Description | Through insecure design the user can just input the price they want, in this case free but could be negative value |
| Images | ![Free Pizza](./images/selfAttackFreePizza.png) User got free pizza includes `.sh` code for the attack |
| Corrections | Verify price of the pizza orders before creating the order |

#### Attack 3: Exposes Internal details in API errors Attack

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Mishandled Exceptions |
| Severity | 1 |
| Description | Stack Trace is exposed to the caller when the errors occur |
| Images | ![Exposes Internal Information](./images/selfAttackExposesInternalInfo.png) exposed Stacktrace and `.sh` code for the attack |
| Corrections | Remove stack trace from the returned JSON error message |

#### Attack 4: No Password Login Attack

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Identification and Authentication Failures |
| Severity | 3 |
| Description | Can log in to any user without a password |
| Images | ![Logged in without password](./images/selfAttackNoPasswordLogin.png) Shows that you can login without a password and the `.sh` file's code for the attack |
| Corrections | Verify that there is a password before allowing them to login |

#### Attack 5: Update user password no expiration

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Doesn't log out users after the password is changed |
| Images | ![Update Password no Logout Attack](./images/selfAttackNoSessionExpire.png) Shows that the password change doesn't expire other sessions and the `.sh` file's code for the attack |
| Corrections | Cause the JWT's to expire when user changes password |

#### Attack 6: Token Doesn't Expire Attack (6 minutes)

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Doesn't log out users after a significant period of time |
| Images | ![No Expiration attack](./images/selfAttackNoSessionExpire.png) The token doesn't expire when the database spins down |
| Corrections | Add JWT expiration condition So Users must log back in every 5 minutes |

### Thomas Jones Attacks

## Peer Attacks

### My Peer attacks

#### Peer Attack 1: Default Admin

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Security Misconfiguration |
| Severity | 3 |
| Description | Uses the default admin password to access the administrator account |
| Images | ![Default Admin](./images/peerAttackDefaultAdmin.png) `.sh` code for my attack with the proof that it passed |

#### Peer Attack 2: Free Pizza

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Insecure Design |
| Severity | 3 |
| Description | Through insecure design the user can just input the price they want, in this case free but could be negative value |
| Images | ![Free Pizza](./images/peerAttackFreePizza.png) User got free pizza includes `.sh` code for the attack |

#### Peer Attack 3: Exposes Internal details in API errors Attack

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Mishandled Exceptions |
| Severity | 0 |
| Description | Stack Trace is not exposed to the caller when the errors occur |
| Images | ![Exposes Internal Information](./images/peerAttackExposesInternalInfo.png) does not expose internal information |

#### Peer Attack 4: No Password Login Attack

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Identification and Authentication Failures |
| Severity | 3 |
| Description | Can log in to any user without a password |
| Images | ![Logged in without password](./images/peerAttackNoPasswordLogin.png) Shows that you can login without a password and the `.sh` file's code for the attack |

#### Peer Attack 5: Update user password no expiration

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Doesn't log out users after the password is changed |
| Images | ![Update Password no Logout Attack](./images/peerAttackNoSessionExpire.png) Shows that the password change doesn't expire other sessions and the `.sh` file's code for the attack |

#### Peer Attack 6: Token Doesn't Expire Attack (6 minutes)

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Doesn't log out users after a significant period of time |
| Images | ![No Expiration attack](./images/peerAttackNoSessionExpire.png) The token doesn't expire when the database spins down |

## Summary of Learnings

I learned a lot, For example I learned that you can forget the fact that you fixed an SQL injection attack earlier in the semester. I've also learned that you need to double check that you are checking for a password. Don't trust the code just given to you. Do some expiration of tokens, and limit the visibility of those tokens to other websites. Restrict your CORS, don't let another website use your tokens. I failed hitting the same password over and over, and over permissive CORS.
