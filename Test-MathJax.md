<p>Let \(X_1,\ldots,X_n\) be a sample of iid Normal(\(\theta,\sigma^2\)), where \(\theta\) is to be estimated using maximum likelihood. The density of a single observation is \[
f(x;\theta)=\frac1{\sqrt{2\pi\sigma^2}}\exp\left[-\frac{(x-\theta)^2}{\sigma^2}\right]\;,
\] so the log likelihood function for a sample of \(n\) is \[
L(\theta) = -\frac12\sum_{i=1}^n{(X_i-\theta)^2\over\sigma^2}-\frac n2\log(2\pi\sigma^2)\;.
\] The maximum likelihood estimator for \(\theta\) is the sample mean \(\bar X\). Plug this into the log likelihood: \[
L(\bar X) = -\frac12\sum_{i=1}^n{(X_i-\bar X)^2\over\sigma^2}-\frac n2\log(2\pi\sigma^2) = -\frac{(n-1)}2 {S_n^2\over\sigma^2} - \frac n2\log(2\pi\sigma^2)
\] where \(S_n^2\) is the sample variance of the \(X_1,\ldots,X_n\). As a function of \(n\), this is asymptotically linear, since \(S_n^2\) tends to \(\sigma^2\) as \(n\to\infty\): \[
L(\bar X)\sim -\frac n2\left(1 + \log(2\pi\sigma^2)\right)
\]</p>