
## problem 2
### algorithm
```
function CheckSimilar(S):
	If more than n/2 similar cards were found in S,return this card.
	otherwise,return NONE

S: all the cards
CheckSimilar(S):
	if(size(S)==1):
		return S[0]
	else:
		Divide S into two parts randomly,named S1, S2
		a1 = CheckSimilar(S1)
		a2 = CheckSimilar(S2)
		if(a1!=NONE):
			for all cards in S,count how many cards are equal to a1
			if(count>n/2):
				return a1
		if(a2!=NONE):
			for all cards in S,count how many cards are equal to a2
			if(count>n/2):
				return a2
		if(a1==NONE & a2==NONE)
			return NONE
	return NONE
```
<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=default">
</script>
### complexity analysis
The recursion is: $$T(n)=2T(n/2)+2n$$  
\\(2T(n/2)\\):  Do CheckSimilar\\((S_i)\\)  
\\(2n\\):  for all cards in S,count how many cards are equal to \\(a_i \\) 
From master theoem:
	$$T(n)=O(nlg(n))$$

<img src="http://chart.googleapis.com/chart?cht=tx&chl=\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" style="border:none;">


<img src="http://www.forkosh.com/mathtex.cgi? \Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}">