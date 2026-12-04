# Sistema de Persistencia de Datos - Banco del Austro (JPA / Hibernate)

Proyecto desarrollado en Java con JPA (Jakarta Persistence) e Hibernate sobre base de datos relacional H2 para la gestión bancaria del **Banco del Austro S.A.**

## Funcionalidades incluidas
- **5 Entidades relacionales:** `Agencia`, `Cliente`, `PerfilFinanciero`, `CuentaBancaria` y `Transaccion` con relaciones `@OneToMany`, `@ManyToOne` y `@OneToOne`.
- **CRUD completo:** Operaciones de creación, lectura, actualización y eliminación sobre `Cliente`.
- **3 Consultas JPQL diferenciadas:**
  1. Cuentas activas con saldo mínimo (`JOIN FETCH`).
  2. Resumen financiero por tipo de cuenta (`COUNT`, `SUM`, `GROUP BY`).
  3. Clientes filtrados por ciudad de agencia y score crediticio.
- **Consulta JPQL con filtrado, ordenamiento y paginación:** Búsqueda de transacciones por tipo y monto mínimo, ordenadas por monto/fecha y paginadas con `setFirstResult()` y `setMaxResults()`.
