We use Root Mean Squared Logarithmic Error Python based kernel to fit error difference between historical pattern of scams and test subject 

75% weight 

The RMSLE is calculated as

ϵ=1n∑i=1n(log(pi+1)−log(ai+1))2−−−−−−−−−−−−−−−−−−−−−−−−−−√
Where:

ϵ is the RMSLE value (score)
n is the total number of observations in the (public/private) data set,
pi is your prediction of price, and
ai is the actual sale price for i. 
log(x) is the natural logarithm of x

RMSLE - 1 is highsest 75 and 0.1 is 7.5

**PLUS**

25%

Adjust with existing 2,500+ known scam wallet + Added trusted sources
Size of wallet, transactions, ranking. Most scammy is 25 and the least 0

OUTPUT

For every row in the dataset, wallet address and risk score.  Example -

0xbceaa0040764009fdcff407e82ad1f06465fd2c4, 100
