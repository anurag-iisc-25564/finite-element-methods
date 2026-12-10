# Finite Element Methods — from CAD to Solution

A learning repository documenting the full simulation pipeline:

```
CAD geometry  →  Gmsh meshing  →  FEniCSx (DOLFINx) solve  →  post-processing
```

This repo is for people who want to **use** FEniCSx, and also for those who want to **understand what it does under the hood**. Alongside the tool-based workflows, it has hand-written Python FEM codes that rebuild the core ideas (shape functions, assembly, boundary conditions, solvers) from scratch.

---

## Repository structure

| Folder | What's inside |
|---|---|
| [`01-cad/`](01-cad/README.md) | CAD notes, geometry files, and design results |
| [`02-gmsh/`](02-gmsh/README.md) | Gmsh notes, meshing methods for CAD designs |
| [`03-fenicsx/`](03-fenicsx/README.md) | FEniCSx integration and methodology |
| [`04-handcoded-fem/`](04-handcoded-fem/README.md) | Pure Python/NumPy FEM implementations |
| [`05-projects/`](05-projects/README.md) | In-depth personal projects |
| [`06-notes/`](06-notes/README.md) | Obsidian vault with day-to-day learning notes |                                              |

Each folder has its own `README.md` explaining its contents and the order to read them in.

---

## Learning path

1. **CAD**: build or import the geometry
2. **Gmsh**: mesh it, tag boundaries and regions with physical groups
3. **FEniCSx**: load the mesh, write the variational problem, solve, visualise
4. **Hand-coded FEM**: rebuild the same problems by hand and compare against FEniCSx
5. **Projects**: apply everything to a real problem

---

## Hand-coded FEM — why?

FEniCSx hides a lot behind a few lines of UFL. The `04-handcoded-fem/` codes make each step explicit:

- [ ] 1D Poisson with linear elements: element matrices, global assembly, Dirichlet BCs
- [ ] Convergence study: error vs. mesh size, compared with the analytical solution
- [ ] 2D Poisson on triangles: reference element, Jacobian mapping, quadrature
- [ ] Reading a Gmsh `.msh` mesh without FEniCSx
- [ ] Side-by-side comparison with the DOLFINx result for the same problem

---

## Projects

| Project | Description | Status |
|---|---|---|
| _TBD_ | | 🔜 planned |

---

## Environment

- OS: Ubuntu
- Python 3.14.4
- FEniCSx / DOLFINx: 0.11.0
- Gmsh: 4.15.2

All dependencies are listed in [`environment.yml`](environment.yml).

```bash
git clone https://github.com/anurag-iisc-25564/finite-elements-methods.git
cd finite-elements-methods
conda env create -f environment.yml
conda activate fenicsx
```


---

## References

- [FEniCSx tutorial — Jørgen S. Dokken](https://jsdokken.com/dolfinx-tutorial/)
- [Gmsh documentation](https://gmsh.info/doc/texinfo/gmsh.html)
- [DOLFINx documentation](https://docs.fenicsproject.org/dolfinx/main/python/)

---

## Author

Anurag. Feedback and issues are welcome.
