# Data-Modelling-Nightmare-Project-
Things I applied in the project:
Explored the available tables and understood what each table represents.
Identified the grain of the different fact tables.
Distinguished between facts and dimensions based on their purpose and level of detail.
I applied what I learned about cardinality, filter direction, active and inactive relationships.
Applied more advanced modelling concepts such as role playing dimensions, bridge tables, shared dimensions, special fact types, dimensions that may initially be hidden within other tables.
I also created a dedicated data table and worked on core measures to support the analysis.
Another important part of the project was implementing Row Level Security (RLS) to control the data which different users can access.
Only merge tables that have the same grain and never merge one to many as rows get duplicated.
Every column must earn its place because extra columns waste space and slow performnance.
_key is a surrogate key created in Power BI and _id is the natural key from the source.
Fact less facts and accumulating snapshots solve problems that regular facts can't.
Protect the core model and secure only what the requirements need.

<img width="1920" height="1080" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/07b8e452-941a-4704-b3aa-b1865e75813a" />

