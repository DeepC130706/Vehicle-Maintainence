# Non-Functional Requirements (NFRs)

1. **Usability**: The system (conceptual UI) must be intuitive and require minimal steps to record a service.  
2. **Reliability**: Conceptual data model ensures consistency and integrity of service records.  
3. **Maintainability**: Clear modular design, with separate layers for presentation, logic and data.  
4. **Performance**: Design supports fast queries for up to 10k records in local SQLite-like store.  
5. **Security (conceptual)**: Sensitive information is not included; access control recommended in implementation.  
6. **Portability**: The design can be implemented on multiple platforms (web or local desktop).
