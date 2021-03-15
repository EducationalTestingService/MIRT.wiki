The unit used for a list which, for each integer _b_ from 1 to _B_ includes the name of parameter <img src="https://render.githubusercontent.com/render/math?math=\beta_b">, the estimated parameter
<img src="https://render.githubusercontent.com/render/math?math=\hat{\beta}_b">, the estimated asymptotic standard deviation
<img src="https://render.githubusercontent.com/render/math?math=\hat{\sigma}(\hat{\beta}_b)"> of <img src="https://render.githubusercontent.com/render/math?math=\hat{\beta}_b"> derived from
the square root of row _b_ and column _b_ of the estimated
asymptotic covariance matrix

![\begin{equation*}
\widehat{\Cov}(\hat{\boldsymbol{\beta}})=
\mathbf{T}[-\nabla^2\ell_V(\hat{\boldsymbol{\gamma}})]^{-1}[-\nabla^2\ell(\hat{\boldsymbol{\gamma}})]
[-\nabla^2\ell_V(\hat{\boldsymbol{\gamma}})]^{-1}\mathbf{T}'
\end{equation*}](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cbegin%7Bequation%2A%7D%0A%5Cwidehat%7B%5CCov%7D%28%5Chat%7B%5Cboldsymbol%7B%5Cbeta%7D%7D%29%3D%0A%5Cmathbf%7BT%7D%5B-%5Cnabla%5E2%5Cell_V%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%5E%7B-1%7D%5B-%5Cnabla%5E2%5Cell%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%0A%5B-%5Cnabla%5E2%5Cell_V%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%5E%7B-1%7D%5Cmathbf%7BT%7D%27%0A%5Cend%7Bequation%2A%7D)

of <img src="https://render.githubusercontent.com/render/math?math=\hat{\boldsymbol{\beta}}">, the estimated asymptotic standard
deviation <img src="https://render.githubusercontent.com/render/math?math=\hat{\sigma}_L(\hat{\beta}_b)"> of <img src="https://render.githubusercontent.com/render/math?math=\hat{\beta}_b">
derived from the square root of row _b_ and column _b_ of the
Louis (Louis, 1982) estimate

![\begin{equation*}
 \widehat{\Cov}_L(\hat{\boldsymbol{\beta}})=
\mathbf{T}[\boldsymbol{\Phi}_V(\hat{\boldsymbol{\gamma}})]^{-1}\boldsymbol{\Phi}(\hat{\boldsymbol{\gamma}})
[\boldsymbol{\Phi}_V(\hat{\boldsymbol{\gamma}})]^{-1}\mathbf{T}'
\end{equation*}
](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cbegin%7Bequation%2A%7D%0A+%5Cwidehat%7B%5CCov%7D_L%28%5Chat%7B%5Cboldsymbol%7B%5Cbeta%7D%7D%29%3D%0A%5Cmathbf%7BT%7D%5B%5Cboldsymbol%7B%5CPhi%7D_V%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%5E%7B-1%7D%5Cboldsymbol%7B%5CPhi%7D%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%0A%5B%5Cboldsymbol%7B%5CPhi%7D_V%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%5E%7B-1%7D%5Cmathbf%7BT%7D%27%0A%5Cend%7Bequation%2A%7D%0A)

of the asymptotic covariance matrix of <img src="https://render.githubusercontent.com/render/math?math=\hat{\boldsymbol{\beta}}">, and
the estimated asymptotic standard deviation
<img src="https://render.githubusercontent.com/render/math?math=\hat{\sigma}_S(\hat{\beta}_b)"> of <img src="https://render.githubusercontent.com/render/math?math=\hat{\beta}_b"> derived from
the square root of row _b_ and column _b_ of the sandwich estimated
asymptotic covariance matrix

![\begin{equation*}
 \widehat{\Cov}_S(\hat{\boldsymbol{\beta}})=
\mathbf{T}[-\nabla^2\ell_V(\hat{\boldsymbol{\gamma}})]^{-1}\boldsymbol{\Phi}(\hat{\boldsymbol{\gamma}})
[-\nabla^2\ell_V(\hat{\boldsymbol{\gamma}})]^{-1}\mathbf{T}'
\end{equation*}
](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+%5Cbegin%7Bequation%2A%7D%0A+%5Cwidehat%7B%5CCov%7D_S%28%5Chat%7B%5Cboldsymbol%7B%5Cbeta%7D%7D%29%3D%0A%5Cmathbf%7BT%7D%5B-%5Cnabla%5E2%5Cell_V%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%5E%7B-1%7D%5Cboldsymbol%7B%5CPhi%7D%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%0A%5B-%5Cnabla%5E2%5Cell_V%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%5E%7B-1%7D%5Cmathbf%7BT%7D%27%0A%5Cend%7Bequation%2A%7D%0A)

obtained without the assumption that the model holds (Huber, 1967; White, 1980; Haberman, 1989). If the Louis approximation is used for the negative Hessian matrix in implementation of the Newton-Raphson algorithm, then these three estimated asymptotic standard deviations are all the same. If complex sampling is used, then the estimated asymptotic standard deviation <img src="https://render.githubusercontent.com/render/math?math=\hat{\sigma}_C(\hat{\beta}_b)"> of <img src="https://render.githubusercontent.com/render/math?math=\hat{\beta}_b"> derived from
the square root of row _b_ and column _b_ of the estimated asymptotic covariance matrix

![\begin{equation*}
\widehat{\Cov}_S(\hat{\boldsymbol{\beta}})=
\mathbf{T}[-\nabla^2\ell_V(\hat{\boldsymbol{\gamma}})]^{-1}\widehat{\Cov}(\nabla\ell(\boldsymbol{\gamma}))
[-\nabla^2\ell_V(\hat{\boldsymbol{\gamma}})]^{-1}\mathbf{T}'.
\end{equation*}
](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+%5Cbegin%7Bequation%2A%7D%0A%5Cwidehat%7B%5CCov%7D_S%28%5Chat%7B%5Cboldsymbol%7B%5Cbeta%7D%7D%29%3D%0A%5Cmathbf%7BT%7D%5B-%5Cnabla%5E2%5Cell_V%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%5E%7B-1%7D%5Cwidehat%7B%5CCov%7D%28%5Cnabla%5Cell%28%5Cboldsymbol%7B%5Cgamma%7D%29%29%0A%5B-%5Cnabla%5E2%5Cell_V%28%5Chat%7B%5Cboldsymbol%7B%5Cgamma%7D%7D%29%5D%5E%7B-1%7D%5Cmathbf%7BT%7D%27.%0A%5Cend%7Bequation%2A%7D%0A)

In listening9.txt, unitbeta is 11. An example of output appears in listeningbeta.csv. In this example, all expressions for standard errors yield rather similar results. The third column is <img src="https://render.githubusercontent.com/render/math?math=\hat{\sigma}(\hat{\beta}_b)">, the fourth column is <img src="https://render.githubusercontent.com/render/math?math=\hat{\sigma}_L(\hat{\beta}_c)">, and the fifth column is <img src="https://render.githubusercontent.com/render/math?math=\hat{\sigma}_S(\hat{\beta}_b)">.  In listeningp2.txt, an artificial example of complex sampling is provided in which primary sampling units are defined in terms of a sequence number. In this case, unitbeta is 11. The corresponding file is listeningpbeta.csv. Because the example is artificial, the added column for <img src="https://render.githubusercontent.com/render/math?math=\hat{\sigma}_C(\hat{\beta}_b)"> is quite similar to the other columns.