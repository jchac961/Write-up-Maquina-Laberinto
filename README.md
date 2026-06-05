<img width="661" height="276" alt="Captura de pantalla 2026-06-05 003603" src="https://github.com/user-attachments/assets/a91dabae-22db-4137-9297-7fcc26e533e4" />

# Write-up-Maquina-Laberinto

Maquina de la plataforma www.whoami-labs.com

Inicie la maquina vulnerable

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 104209" src="https://github.com/user-attachments/assets/b84d4018-12c2-445c-ad10-8cca0365b18c" />

# RECONOCIMIENTO

Una vez iniciada la maquina vulnerable realice un escaneo de puertos utilizando la herramienta nmap

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 104232" src="https://github.com/user-attachments/assets/93883bb6-415e-40d0-ad26-32fb835c2df9" />

Luego realice un fuzzing para verificar los directorios que contenia la maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 104237" src="https://github.com/user-attachments/assets/d9bc9e46-6292-4098-885d-a6b452154120" />

Verificamos los directorios que nos arrojo el fuzzing utilizando un navegador

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 104324" src="https://github.com/user-attachments/assets/8ff4caac-cc8c-4c22-ba63-e36c95892fd2" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 104330" src="https://github.com/user-attachments/assets/a713c837-70ea-44de-baa2-de6d34e4e333" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 104335" src="https://github.com/user-attachments/assets/a7ec3025-b875-442a-9c4e-a09720951b5b" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 105633" src="https://github.com/user-attachments/assets/7acf2a79-ad65-4e16-a34c-20d4218184f8" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 152153" src="https://github.com/user-attachments/assets/7537817f-6c1f-4eda-8b1c-788e4fbb90fa" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 152212" src="https://github.com/user-attachments/assets/a04e7d69-559d-409a-ab2c-47528689879e" />

Luego de esto cree dos diccionarios utilizando la herramient CeWL, uno llamado usuarios.txt y el otro llamado palabras_base

<img width="1920" height="960" alt="Captura de pantalla 2026-06-05 005326" src="https://github.com/user-attachments/assets/d6658577-3348-4261-86b2-948e0a5d2cb2" />

<img width="1920" height="961" alt="Captura de pantalla 2026-06-05 005433" src="https://github.com/user-attachments/assets/82132048-f2a3-42ca-9af1-6b97027f5483" />

Ya teniendo este diccionario lo que hice fue pedir a la herramienta john que me hiciera un diccionario masivo con conbinaciones de palabras, mayusculas, minusculas, numeros, caracteres y demas

<img width="1920" height="983" alt="Captura de pantalla 2026-06-03 131436" src="https://github.com/user-attachments/assets/93df960d-490b-42f8-897a-c98ae3dd9527" />

Una vez tuve ambos diccionarios puse a nuestra herramienta amiga hydra a tratar de buscar credenciales para intentar ingresr por ssh

<img width="1920" height="998" alt="Captura de pantalla 2026-06-03 151649" src="https://github.com/user-attachments/assets/13ece5e4-55a1-4e6d-9407-09914d093feb" />

# EXPLOTACION

Pasadas muuuuchaaas horas finalmente me encontro un usuario al igual que una contraseña

<img width="1920" height="181" alt="Captura de pantalla 2026-06-03 162318" src="https://github.com/user-attachments/assets/305cf477-cae6-43df-80da-245b22a26a34" />

Intente el ingreso por ssh y logramos el ingreso

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 162340" src="https://github.com/user-attachments/assets/db010b36-5d55-48e1-a5ee-573522080474" />

Ya dentro de la maquina procedi a buscar la flag de usuario

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 162352" src="https://github.com/user-attachments/assets/c7d378ec-a9ca-4cf3-9d96-5deeb0526b77" />

# ESCALADA DE PRIVILEGIOS

Verificamos los binarios para intentar escalar privilegios

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 162440" src="https://github.com/user-attachments/assets/38b78fc9-1b0c-4d1e-9b0a-64736ef13715" />

Verifique cronjobs, capbilities sin encontrar nada funcional; sin embargo dentro de los binarios encontre el de nmap que pense que podia utilizar para escalar privilegios pero cuando lo utilizaba hacia el intendo de levantar la sesion como root pero enseguda se detenia y enviaba un error, por lo que super que por ese lado realmente no era

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-03 162706" src="https://github.com/user-attachments/assets/0c6ec31c-c3bd-4497-8ea6-d3bd12c4c00e" />

Liste los procesos de la maquina y encontre uno que biscando información supe que ejecutandose como root era potencialmente peligroso, asi que procedi a verificar sus permisos

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-05 011325" src="https://github.com/user-attachments/assets/be6c6315-fbc7-4400-a462-5f206f373f44" />

Y en efecto tenia los permisos mal configurados ya que el usuario root tenia el suid activo, y el grupo de admin_user podia leer, ejecutar y escribir, por lo cual podia utilizarlo, asi que procedi a hacer uso de el y ver que pasaba

<img width="1920" height="218" alt="Captura de pantalla 2026-06-04 232906" src="https://github.com/user-attachments/assets/a3e0d30d-dbbd-4190-bbfe-131da2697956" />

Obtuve acceso como root

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-04 232545" src="https://github.com/user-attachments/assets/c42fc3bc-735f-494e-aa3a-35435226851f" />

Ya dentro no me quedo mas que buscar la flag

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-04 232941" src="https://github.com/user-attachments/assets/4f962a12-61ed-451a-b29c-1df8e5815bc0" />

De esta manera culminamos este laboratorio

<img width="1920" height="1140" alt="Captura de pantalla 2026-06-05 012043" src="https://github.com/user-attachments/assets/8773a1fa-91b9-4abd-8224-2f73497287fc" />

<img width="2688" height="1596" alt="Imagen Powned JCpty1391" src="https://github.com/user-attachments/assets/66311762-09a0-41db-9675-55fe375e2655" />





