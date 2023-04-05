## Describing a few important Data Structures in Matlab
>This section will help with identifying the support Matlab has. Is will handle questions like:
>* Is there a simple way to implement my problem?
>* How is the defined library supported/used?

---

#### Machine Learning Toolbox
> The Machine Learning Toolbox is a powerful toolbox that provides a ton of useful methods to simplify your programming.

```matlab
X = randn(1000, 10); % 1000 samples with 10 features
Y = randn(100, 10); % 100 samples with 10 features

D = pdist2(X, Y);
```

```bash
The above code will calculate the Euclidean distance between two points and is very useful in machine learning/statistics
The below code would be required to complete this problem otherwise.
```

```matlab
function group = get_euc(trainers, testers)
    % get the number of test points
    num_tests = size(testers, 1);
    
    % get the number of training points
    num_trainers = size(trainers, 1);
    
    % initialize the distance matrix
    distances = zeros(num_tests, num_trainers);
    
    % compute the Euclidean distance between each test point and each training point
    for i = 1:num_tests
        for j = 1:num_trainers
            % compute the Euclidean distance between the i-th test point and the j-th training point
            diff = testers{i, 1:end-1} - trainers{j, 1:end-1};
            distances(i,j) = sqrt(sum(diff.^2));
        end
    end
    
    % return the distance matrix
    group = distances;
end
```
