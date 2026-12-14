---
layout: pi_article
issue_slug: "tap1-so02"
volume: 1
issue: 2
year: 2017
slug: "09-classification-of-coarse-grained-steady-euler-flows"
section: "Đường vào Toán học"
title: "Classification of coarse-grained steady Euler flows"
author: "Toan T. Nguyen"
pages: "35-36"
lang: en
permalink: /pi/tap1-so02/09-classification-of-coarse-grained-steady-euler-flows/
---

Given an object, Newton’s second law asserts that

$$F = ma,$$

where $$F$$ is the force acting on the object, $$m$$ - its mass, and $$a$$ denotes the acceleration.

Next, consider a container $$\Omega \subset \mathbb{R}^3$$ of fluids (water, air, or gas), which consist of billions and billions of tiny molecules. Pretend that the fluid is so dense that each position in $$\Omega$$ corresponds to a fluid molecule, and the only force between fluid molecules is the pressure. *(For real fluid flows, there is also a contribution from friction or so called viscous force and other forces such as gravity).*

Leonhard Euler, back in 1757, then wrote down the first ever-written partial differential equations, describing the dynamics of fluids: precisely, the Euler equations

$$\ddot{X}(t) = -\nabla_x p,$$

simply a continuum version of Newton’s second law *(Justification of this “simply continuum version” from Newton to Euler is the famous Hilbert’s 6-th problem, which is open)*, enforcing the conservation of mass: the volume of any fluid bucket remains unchanged in time. Fluids can be deformed, but the total mass or volume remains constant *(This assumption is called incompressibility. Air or gas is in fact compressible, but water is well modeled by the incompressible flows)*. Here, $$p$$ the pressure and $$X(t)$$ denotes the trajectory of fluid molecules with respect to time. The time derivative is along the fluid trajectory with corresponding velocity field $$u(x, t)$$. Hence, the dot derivative is in fact

$$\dot{} = \partial_t + u \cdot \nabla_x.$$

Even after more than two centuries, there is very little known about the long-time dynamics of such a Euler flow: is there turbulent? does it converge to equilibrium? In fact, the only asymptotic result for this very Euler flow is done within last two years, known as inviscid damping around a very special linear shear flow (Couette flow). Take a balloon full of smelly gas, and release it in a room. The dynamics of the gas will soon reach to its equilibrium (or else, you’ll die?). Observe also that the flows tend to converge to a uniformly distributed flow, possibly except a lot of very highly oscillations between particles (what is the graph of $$\sin(nx)$$ or $$\cos(nx)$$, when $$n \to \infty$$?).

This motivates the statistical approach: what is the long time dynamics of Euler flows *(As it’s not even known if there are global-in-time solutions to the 3D problem, this question only makes sense for 2D flows where global-in-time smooth solutions are known)*, retaining on the first few Fourier modes? The first step is the following problem.

**Problem 1.** Classification of periodic steady Euler flows with finite Fourier modes (known as coarse-grained flows). Precisely, prove that only such flow is a shear flow or a Beltrami flow. *(By definition, these are such flows whose Fourier frequency is supported on a circle or a line passing through zero).*

Focus on 2D flows. Steady = time-independent Euler flows, writing in term of vorticity $$\omega = \nabla^\perp \cdot u$$ simply read

$$u \cdot \nabla \omega = 0.$$

Even more convenience, it suffices to construct a scalar stream function $$\phi$$ *(Then, velocity is defined by $$u = \nabla^\perp \phi$$ and vorticity is $$\omega = \Delta \phi$$)* so that

$$\nabla^\perp \phi \cdot \nabla \Delta \phi = 0,$$

in which $$\nabla$$ denotes the usual gradient vector $$(\partial_x, \partial_y)$$ and $$\nabla^\perp$$ is the orthogonal vector $$(\partial_y, -\partial_x)$$, and $$\Delta = \partial_x^2 + \partial_y^2$$, the usual Laplacian. The question is then to solve (1) in Fourier, assuming that $$\phi$$ is written as a finite combination of finite Fourier modes. That is, Problem 1 for 2D flows reduces to the following problem.

**Problem 2.** Let $$A$$ be any bounded subset of $$\mathbb{Z}^2 \setminus \{0\}$$. Assume that

(i) $$A$$ is symmetric; that is, if $$k \in A$$ then so is $$-k$$.

(ii) For each pair $$k, l \in A$$, then either $$k^\perp \cdot l = 0$$ or $$\lvert k \rvert = \lvert l \rvert$$.

Prove that $$A$$ lies on a circle or a line passing through zero in $$\mathbb{Z}^2$$.
