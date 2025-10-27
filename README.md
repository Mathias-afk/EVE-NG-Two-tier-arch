# EVE-NG-Two-tier-arch
Two-tier-architecture
Laboratorio desarrollado por hegdepavankumar

En este laboratorio se configura un Router cisco para permitir la salida a Internet de una red LAN interna.  

El objetivo principal fue:
- Configurar **interfaces inside/outside** para NAT.
- Permitir salida a Internet desde las PCs de la red interna.
- Verificar la conectividad.

> 💡 Nota: En este entorno, EVE-NG ya realiza el NAT externo. por lo qeu, aunque el router está configurado correctamente, no se registran traducciones ya que el tráfico es NATeado por el host.

---

*** 🖥️ Topología ***


<img width="807" height="723" alt="image" src="https://github.com/user-attachments/assets/01a8e094-164c-4008-bb17-4bd555343a4f" />


*** Router config ***


<img width="714" height="596" alt="R1 conf" src="https://github.com/user-attachments/assets/583be86a-0f9b-49a1-accb-4fdeadd68a65" />



*** Router NAT (PAT) *** 
* ACL 1 define QUE direcciones privadas seran traducidas (LAN)
* Ip nat inside/outside para definir el rol de la interfaz
* IP nat inside source list 1 interface .. overload lo que hace es activar la traduccion dinamica con sobrecarga (PAT) (En este caso no podemos observar la traduccion real ya que EVE-NG hace NAT al host, pero si la interfaz G0/1 estuviese conectada a una red externa real o simulada podriamos ver las conversiones activas)


<img width="619" height="491" alt="R1ACLNATPAT" src="https://github.com/user-attachments/assets/8113c009-c9d9-4f8a-a2a4-4b3461feb0f2" />


*** Switch config vlan and ports in range ***

<img width="712" height="132" alt="SWvlancr" src="https://github.com/user-attachments/assets/906d704f-7b54-4580-a486-d2387afd014a" />



<img width="666" height="347" alt="intR" src="https://github.com/user-attachments/assets/4d92a56c-3b20-443a-acfc-4c20338b91bb" />


Verificaciones en R1 y PC.


**R1**


<img width="682" height="965" alt="image" src="https://github.com/user-attachments/assets/ef383af8-722a-4a93-9d27-0a0ec3db1372" />




**VPC**

<img width="632" height="917" alt="Test conectividad PC1" src="https://github.com/user-attachments/assets/86a26c17-e8f8-42c2-8fe1-9cbb416938e8" />

