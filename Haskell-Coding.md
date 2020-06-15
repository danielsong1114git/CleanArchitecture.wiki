### 目录
[函数](#01)

[递归函数替换for语句: 计算和,阶乘,范围合计, 复制多少个字符, fibonacci数列](#02)

[list 模式匹配表格](#03)

[list函数用法:生成一个范围的list, list求和,长度,第一个元素,最后一个元素,头部插入,尾部插入, 交换头部两个元素, 交换尾部两个元素, List中查找元素](#04)

[List 内建常用函数](#05)

[List 函数编程范例套路: 拼接两个List, 反转, 交叉拼接两个List, Nat是否相等, ](#06)

[递归数据类型: 计算Nat层数, 增加一个Nat, Nat转换为Int, Int转换Nat](#07)

[表达式和表达式显示的字符串"1+2", 之间的互转](#08)

[List 函数: 获取第二小元素, 排序, 判断为空, 判断只有一个元素](#09)

[List: map, zipWith, filter](#10)

[函数组合: 运行完成后的结果, 传给另外一个函数, 继续运行](#11)

[Foldl And Foldr](#12)

[Tree的函数: list的length和tree的size, depth, tree的节点转换为list, tree的叶子转换为list, treeMap, 元素是否在tree中, tree中最大元素, 最小的元素](#13)

[RoseTree操作: RoseTree的size, 获取RoseTree的叶子List, RoseTree的节点转换为list, rosetree Map, binaryTree转换为RoseTree](#14)

[Type Class 继承图示](#16)

[Instances 对于自己的子类的函数, 开发: 自己的显示函数show, (==), (>=)等函数](#17)

[binary search trees: 判断是否包含某个元素, 最大值, 最小值, 判断是否是BSTree, 插入元素等](#18)

[运行效率分析: O(1),O(n)....](#19)

<a name="01"></a>
### 整数函数
![Integer函数](https://images.gitee.com/uploads/images/2020/0614/081810_a7d82045_7661530.png "01.png")
### 浮点数函数
![浮点数函数](https://images.gitee.com/uploads/images/2020/0614/081947_8dba64a7_7661530.png "02.png")


<a name="02"></a>
### 递归函数替换for语句: 计算和,阶乘,范围合计, 复制多少个字符, fibonacci数列
```haskell
-- Computes the sum of all numbers up to and including n.
sumNumbers :: Integer -> Integer
sumNumbers n 
    | n < 0 = error "sumNumbers: Negative inputs invalid" 
    | n == 0 = 0
    | otherwise = n + sumNumbers(n - 1)


factorial :: Integer -> Integer
factorial n
    |n < 0 = error "factorial: Negative inputs invalid" 
    |n == 0 = 1
    |otherwise = n * (factorial (n-1))


rangeSum :: Integer -> Integer -> Integer
rangeSum n m 
    |n > m = error "rangeSum: the first argument must samll than the second argument"
    |n == m = m
    |otherwise = n + rangeSum (n + 1) m


fibonacci :: Integer -> Integer
fibonacci n
    |n < 0 = error "fibonacci: input argument must be large then zero"
    |n == 0 = 0
    |n == 1 = 1
    |otherwise = fibonacci (n-2) + fibonacci (n-1)


copy :: Integer -> Char -> String
copy n c
    |n < 0 = error "copy: Cannot have negative copies of a character"
    |n == 0 = []
    |otherwise = c : copy (n-1) c
```

<a name="03"></a>
### list 模式匹配表格
![](https://images.gitee.com/uploads/images/2020/0614/083721_47e4c021_7661530.png "03.png")


<a name="04"></a>
### list函数用法:生成一个范围的list, list求和,长度,第一个元素,最后一个元素,头部插入,尾部插入, 交换头部两个元素, 交换尾部两个元素, List中查找元素
```haskell
rangeList :: Integer -> Integer -> [Integer]
rangeList n m
    |n > m = error "rangeList: the first argument must samll than the second argument"
    |n == m = [n]
    |otherwise = n : rangeList (n + 1) m

sumList :: [Integer] -> Integer
sumList list = case list of
    []   -> 0
    x:xs -> x + sumList xs 

lengthList :: [Integer] -> Integer
lengthList list = case list of 
    []      -> 0
    x:xs    -> 1 + lengthList xs

firstList :: [Integer] -> Integer
firstList list = case list of 
    []      -> error "firstList: the list is empty"
    x:xs    -> x

lastList :: [Integer] -> Integer
lastList list = case list of 
    []      -> error "lastList: the list is empty"
    [x]     -> x

prepend :: Char -> String -> String
prepend c list = c : list

append :: Char -> String -> String
append c list = list ++ c:[]

swapFirstTwo :: [Integer] -> [Integer]
swapFirstTwo list = case list of 
    []      -> error "swapFirstTwo: the input list must have two or more element"
    [x]     -> [x]
    x:y:zs  -> y : x : zs

swapLastTwo :: [Integer] -> [Integer]
swapLastTwo list = case list of 
    []      -> error "swapLastTwo: the input list must have two or more element"
    [x]     -> [x]
    [x,y]   -> [y,x]
    x:xs    -> x : swapLastTwo xs

find :: Integer -> [Integer] -> Bool
find n list = case list of 
    []      -> error "find: the list have no element"
    [x]     -> x == n
    x:xs    -> (x == n) || find n xs

```

<a name="05"></a>
### List 内建常用函数
![](https://images.gitee.com/uploads/images/2020/0614/084444_713505c4_7661530.png "04.png")

<a name="06"></a>
### List 函数编程范例套路: 拼接两个List, 反转, 交叉拼接两个List, Nat是否相等, 
```haskell
join' :: [a] -> [a] -> [a]
join' f s = case f of 
    []        -> case s of 
                    []      -> []
                    y:ys    -> y : (join' [] ys) 
    x:xs      -> x : (join' xs s)

rev :: [a] -> [a]
rev [] = []
rev (x:xs) = rev(xs) ++ x:[]


-- 关键需要有l  一个新的list  作为返回
fastRev :: [a] -> [a]
fastRev list = r list []
    where
        r []     l = l
        r (x:xs) l = r xs (x:l)


riffle :: [a] -> [a] -> [a]
riffle [] [] = []
riffle [] (y:ys) = y : (riffle [] ys)
riffle (x:xs) [] = x : (riffle xs [])
riffle (x:xs) (y:ys) = x : y : (riffle xs ys)

```

<a name="07"></a>
### 递归数据类型: 计算Nat层数, 增加一个Nat, Nat转换为Int, Int转换Nat
```haskell
-- 
natEq :: Nat -> Nat -> Bool
natEq x y = (dec (x) 0 ) == (dec (y) 0)
    where 
        dec :: Nat -> Integer -> Integer
        dec v n = case v of 
            Z   -> 0
            S Z -> n
            S _ -> dec (decrement v) (n + 1)

-- return the Nat level count
natLevelCount :: Nat -> Integer -> Integer
natLevelCount v n = case v of 
    Z   -> 0
    S Z -> n
    S _ -> natLevelCount (decrement v) (n + 1)

-- addNat is add second argument level
addNat :: Nat -> Nat -> Nat
addNat x y = inc x (natLevelCount y 1)
    where 
        inc :: Nat -> Integer -> Nat
        inc z n 
            |n == 0 = z
            |n == 1 = increment z
            |otherwise = inc (increment z) (n - 1)
    
natToInt :: Nat -> Integer
natToInt v = natLevelCount' v 1
    where 
        natLevelCount' :: Nat -> Integer -> Integer
        natLevelCount' v n = case v of 
            Z   -> 0
            S Z -> n
            S _ -> natLevelCount' (decrement v) (n + 1)

intToNat :: Integer -> Nat
intToNat m = inc Z m
    where 
        inc :: Nat -> Integer -> Nat
        inc z n 
            |n == 0 = z
            |n == 1 = increment z
            |otherwise = inc (increment z) (n - 1)


```

<a name="08"></a>
### 表达式和表达式显示的字符串"1+2", 之间的互转
```haskell
-- | The `showExpression` function reads a list of tokens to return a string
-- >>> showExpression [Num 3.2,Plus,Num 2.3]
-- "3.2 + 2.3"
showExpression :: Expression -> String
showExpression []     = ""
showExpression (e:es) = case e of
    Plus      -> " + "  ++ showExpression es
    Minus     -> " - "  ++ showExpression es
    Num x     -> show x ++ showExpression es

-- | `evalStringExpression` evaluates a string containing a valid numberical 
-- expression and returns the evaluated expression
-- >>> evalStringExpression "3.2 + 4.2 - 5.3 - 2.1"
-- "0.0"
evalStringExpression :: String -> String
evalStringExpression s = showExpression (eval (tokenise s))

```

<a name="09"></a>
### List 函数: 获取第二小元素, 排序, 判断为空, 判断只有一个元素
```haskell
-- | test empty list about secondMinimum function 
testEmptyList :: [Int] -> Bool
testEmptyList list = (secondMinimum list) == Nothing

-- | (White box test) 
-- >>> testOneElementList [2]
-- True
--
-- | test only one element list about secondMinimum function 
testOneElementList :: [Int] -> Bool
testOneElementList list = (secondMinimum list) == Nothing

-- | get a second minimum int from a int list
secondMinimum :: [Int] -> Maybe Int
secondMinimum list = case mySort list of 
    []      -> Nothing
    [x]     -> Nothing
    x:y:zs  |x < y -> Just y 
            |otherwise -> secondMinimum (y:zs)

-- | sort a integer list 
mySort :: [Int] -> [Int]
mySort [] = [] 
mySort (x:xs) = ins x (mySort xs)
    where
        -- | 插入一个整数到排序后的列表中的正确位置
        ins :: Int -> [Int] -> [Int]
        ins x [] = x : []
        ins x (y:ys) 
            |x <= y = x : y : ys
            |otherwise = y : (ins x ys)

-- | another method to get secondmini int element from int list
-- todo: have some bugs?
secondMinimum' :: [Int] -> Maybe Int
secondMinimum' [] = Nothing
secondMinimum' [x] = Nothing
secondMinimum' (x:y:zs) 
    |x <= y    = moveElement x y zs
    |otherwise = moveElement y x zs
    where 
        moveElement :: Int -> Int -> [Int] -> Maybe Int
        moveElement m n [] = Just n
        moveElement m n [w]
            |( m == w ) && ( n == w ) = Nothing
            |( m == n ) && ( n < w ) = Just n
            |m > w               = Just m
            |(m <= w) && (w < n) = Just w
            |otherwise           = Just n
        moveElement m n (w:ws)
            |m > w               = moveElement w m ws
            |(m <= w) && (w <= n) = moveElement w n ws
            |otherwise           = moveElement m n ws


```

<a name="10"></a>
### List: map, zipWith, filter
![](https://images.gitee.com/uploads/images/2020/0614/123308_2df6e5e1_7661530.png "1.png")
```haskell
myMap :: (a -> b) -> [a] -> [b]
myMap f list = case list of
    []   -> []
    x:xs -> (f x) : (myMap f xs)
-- | returns the same list, but only keeping those elements for which
-- the function evaluated to `True`
myFilter :: (a -> Bool) -> [a] -> [a]
myFilter func list = case list of 
    []     -> []
    x:xs    |(func x)   -> x : myFilter func xs 
            |otherwise  -> myFilter func xs    


-- | input two list, and return taking pairs of successive elements from
-- each list, and applying the operation
myZipWith :: (a -> b -> c) -> [a] -> [b] -> [c]
myZipWith op list1 list2 = case ( list1, list2 ) of 
    ( [], [] )      -> []
    ( [], y:ys)     -> []
    ( x:xs, [])     -> []
    ( x:xs , y:ys ) -> ( op x y ) : ( myZipWith op xs ys )


repeatApply :: (a -> a) -> Integer -> a -> a
repeatApply f n x 
    |n == 1 = f x
    |otherwise = repeatApply f (n - 1) (f x) 

```

<a name="11"></a>
### 函数组合: 运行完成后的结果, 传给另外一个函数, 继续运行
```haskell
-- | compose two function as one input value
compose :: (a -> a) -> (a -> a) -> a -> a
compose f g x = f ( g x )

square :: Integer -> Integer 
square x = x^2

inc :: Integer -> Integer
inc x = x + 1

-- | Computes the function f(x) = (x+1)^2
incThenSquare :: Integer -> Integer
incThenSquare n = compose square inc n 

-- | Computes the function f(x) = x^2 + 1
squareThenInc :: Integer -> Integer
squareThenInc n = compose inc square n 

```

<a name="12"></a>
### Foldl And Foldr
![输入图片说明](https://images.gitee.com/uploads/images/2020/0614/134954_fdfe001f_7661530.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2020/0614/135022_5615edf3_7661530.png "屏幕截图.png")

```haskell
productList :: [Integer] -> Integer
-- productList list = foldLeft (*) 1 list
productList list = foldRight (*) 1 list

allTrue :: [Bool] -> Bool
allTrue list = foldRight (&&) True list

anyTrue :: [Bool] -> Bool
anyTrue list = foldRight (||) False list

concatenate :: [[a]] -> [a]
concatenate list = foldRight (++) [] list

doNothingList :: [a] -> [a]
-- doNothingList list = foldLeft (:) [] list
doNothingList list = foldRight (:) [] list


{-
Exercise 8: Using higher order functions.

Complete the following functions: 
positiveSum, average, magnitude, dot
-}

positiveSum :: [Integer] -> Integer
positiveSum list = foldr (pSum) 0 list
    where 
        pSum :: Integer -> Integer -> Integer
        pSum n m = if n <= 0 then m else n + m

positiveSum’ :: [Integer] -> Integer
positiveSum’ list = foldr (\x y -> if x <= 0 then y else x + y) 0 list

positiveSum'' :: [Integer] -> Integer
positiveSum'' list = foldl (\y x -> if x <= 0 then y else x + y) 0 list


```
**foldr (\x y -> if x <= 0 then y else x + y) 0 list**

x是list中的元素, y是迭代输出的结果

**foldr (\y x -> if x <= 0 then y else x + y) 0 list**

x是list中的元素, y是Acc

<a name="13"></a>
### Tree的函数: list的length和tree的size, depth, tree的节点转换为list, tree的叶子转换为list, treeMap, 元素是否在tree中, tree中最大元素, 最小的元素
```haskell
-- | count element num of a list
lengthList :: [Integer] -> Integer
lengthList list = case list of 
    []      -> 0
    x:xs    -> 1 + lengthList xs

-- | ?
treeSize :: BinaryTree a -> Int
treeSize tree = case tree of 
    Null                -> 0
    Node Null x Null    -> 1
    Node Null x right   -> 1 + (treeSize right) 
    Node left x Null    -> 1 + (treeSize left)
    Node left x right   -> 1 + (treeSize right) + ( treeSize left )


{-
Exercise 2: treeDepth

Write a function that computes the depth of a tree, which is defined as
the length of the longest path from the root node down to any leaf.
-}

-- | ?  treeDepth 是否在下面中运行了多次? ((treeDepth right) > ( treeDepth left ) -> 1 + treeDepth right)
treeDepth :: BinaryTree a -> Integer
treeDepth tree = case tree of 
    Null                -> 0
    Node Null x Null    -> 1
    Node Null x right   -> 1 + (treeDepth right) 
    Node left x Null    -> 1 + (treeDepth left)
    Node left x right    
        |(treeDepth right) > ( treeDepth left ) -> 1 + treeDepth right
        |otherwise                              -> 1 + treeDepth left

{-
Exercise 3: flattentree

Write a function that takes a tree, and returns a list containing
all the elements from that tree. We call such an operation **flattening**
a tree.
-}

-- | ?
flattenTree :: BinaryTree a -> [a]
flattenTree tree = case tree of 
    Null                -> []
    Node Null x Null    -> x : []
    Node Null x right   -> x : (flattenTree right) 
    Node left x Null    -> (flattenTree left) ++ (x:[])
    Node left x right   -> (flattenTree left) ++ (x:[]) ++ ( flattenTree right)
 

{-
Exercise 4: leavesTree

Write a function that takes a tree, and returns a list containing
only the elements in leaf nodes.
-}

-- | 
leavesTree :: BinaryTree a -> [a]
leavesTree tree = case tree of 
    Null                -> []
    Node Null x Null    -> x : []
    Node Null x right   -> leavesTree right 
    Node left x Null    -> leavesTree left
    Node left x right   -> (leavesTree left) ++ (leavesTree right) 

{-
Exercise 5: treeMap

Write a function that works analogously to `map`, by applying a function
to each node in a tree.
-}

-- | 
treeMap :: (a -> b) -> (BinaryTree a) -> (BinaryTree b)
treeMap f tree = case tree of 
    Null                -> Null
    Node Null x Null    -> Node Null (f x) Null
    Node Null x right   -> Node Null (f x) (treeMap f right)
    Node left x Null    -> Node (treeMap f left) (f x) Null
    Node left x right   -> Node (treeMap f left) (f x) (treeMap f right)


{-
Exercise 6: elemTree

Write a function that takes an `Integer`, and checks if it is
present inside a tree of `Integer`'s.
-}

elemTree :: Integer -> (BinaryTree Integer) -> Bool
elemTree n tree = case tree of 
    Null                -> False
    Node Null x Null    -> myEq n x    
    Node Null x right   -> (myEq n x) || (elemTree n right)
    Node left x Null    -> (elemTree n left) || (myEq x n)
    Node left x right   -> (elemTree n left) || (myEq x n) || (elemTree n right) 
    where
        myEq :: Integer -> Integer -> Bool
        myEq m n = if m == n then True else False

{- 
Exercise 7: treeMaximum

Write two functions, to find the minimum and maximum element in a tree
of type `Integer`.
-}

treeMaximum :: BinaryTree Integer -> Integer
treeMaximum tree = treeFunc getMax tree

treeFunc :: (Integer -> Integer -> Integer) -> BinaryTree Integer -> Integer
treeFunc f tree = case tree of 
    Null                -> error "Function treeMaximum: the tree is Null"
    Node Null x Null    -> x
    Node Null x right   -> f x (treeMaximum right) 
    Node left x Null    -> f x (treeMaximum left)
    Node left x right   -> f (f (treeMaximum left) x) (treeMaximum right)

getMax :: Integer -> Integer -> Integer
getMax m n  
    |m <= n = n
    |otherwise = m
        
getMin :: Integer -> Integer -> Integer
getMin m n  
    |m < n = m
    |otherwise = n
        
-- | 根据最大的方法处理
treeMinimum :: BinaryTree Integer -> Integer
treeMinimum tree = treeFunc getMin tree 

```
<a name="14"></a>
### RoseTree操作: RoseTree的size, 获取RoseTree的叶子List, RoseTree的节点转换为list, rosetree Map, binaryTree转换为RoseTree
```haskell
Exercise 8: roseSize

Write a function
that counts the number of elements in a rosetree.
-}

-- | 
roseSize :: RoseTree a -> Integer
roseSize tree = case tree of 
        RoseNode x ys -> 1 + roseNodeSize ys
            where 
                roseNodeSize :: [RoseTree a] -> Integer
                roseNodeSize trees = case trees of 
                    [] -> 0
                    y:ys -> (roseSize y) + (roseNodeSize ys)

{-
Exercise 9: roseLeaves

Write a function
that returns a list of all leaves of the rosetree.
-}

-- | 
roseLeaves :: RoseTree a -> [a]
roseLeaves tree = case tree of 
        RoseNode x [] -> x : []
        RoseNode x ys -> (roseNodeList roseLeaves ys)

-- | mantain list of RoseTree
roseNodeList :: (RoseTree a -> [a]) -> [RoseTree a] -> [a]
roseNodeList f trees = case trees of 
    [] -> []
    y:ys -> (f y) ++ (roseNodeList f ys)

{-
Exercise 10: roseFlatten

Write a function
that returns a list of all elements in the rosetree.
-}

roseFlatten :: RoseTree a -> [a]
roseFlatten tree = case tree of 
        RoseNode x ys -> x : (roseNodeList' ys)
            where 
                roseNodeList' :: [RoseTree a] -> [a]
                roseNodeList' trees = case trees of 
                    [] -> []
                    y:ys -> (roseFlatten y) ++ (roseNodeList' ys)



-- Turns strings into all upper case
allCaps :: String -> String
allCaps x = map toUpper x

{-
Exercise 11: roseMap

Write a function
that takes a function, and applies it to every element of a rosetree.
Test the result by mapping the function `allCaps` to the rosetree `things`.
All the elements should now be written in uppercase.
-}

-- | 
roseMap :: (a -> b) -> RoseTree a -> RoseTree b
roseMap f tree = case tree of 
        RoseNode x ys -> RoseNode (f x) (roseNodeList' ys)
        where 
            -- roseNodeList' :: [RoseTree a] -> [RoseTree b]
            roseNodeList' trees = case trees of 
                []   -> []
                z:zs -> (roseMap f z) : (roseNodeList' zs)

roseMap :: (a -> b) -> RoseTree a -> RoseTree b
roseMap f tree = case tree of 
        RoseNode x ys -> RoseNode (f x) 
(foldl (\x y -> (roseMap f x) : y) [] ys)


{-
Exercise 12: binaryTreeToRose

Write a function
that converts a binary tree to a rosetree. The new rosetree should
have the same structure as the binary tree.

-}

-- |
binaryTreeToRose :: BinaryTree a -> RoseTree a
binaryTreeToRose bTree = case bTree of
    Null                -> error "binaryTreeToRose function: binaryTree is null"
    Node Null x Null    -> RoseNode x []
    Node Null x right   -> RoseNode x ((binaryTreeToRose right) : [])
    Node left x Null    -> RoseNode x ((binaryTreeToRose left) : [])
    Node left x right   -> RoseNode x ((binaryTreeToRose left) : (binaryTreeToRose right) : [])

```

<a name="16"></a>
### Type Class 继承图
![输入图片说明](https://images.gitee.com/uploads/images/2020/0614/162906_57b0552e_7661530.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2020/0614/162918_92daa2d1_7661530.png "屏幕截图.png")

```haskell
cow :: Eq a => Bool -> a -> [a] -> Bool
cow x y z = x && (elem y z)

foo :: Eq a => a -> [a] -> [[a]] -> Bool
foo x y z = (elem x y) && (elem y z)

bar :: Num a => a -> Maybe a -> a
bar x y = case y of
    Nothing -> x
    Just z  -> x + z

snap :: (Ord a, Show a) => a -> a -> String 
snap x y
    |x > y = show x
    |otherwise = show y


```

<a name="17"></a>
### Instances: 类的继承关系体现, 子类可以实现父类的方法, 增加方法
```haskell
instance Show Fruit where
	show fruit = case fruit of
		Apple -> "An apple."
		Banana -> "A banana! Yum!"
		Orange -> "Yuck, an orange."

data Nat = Z | S Nat
    deriving (Show)

-- | 
instance Eq Nat where
    (==) x y = (natLevelCount x) == (natLevelCount y)

-- |
instance Ord Nat where
    (<=) x y = (natLevelCount x) <= (natLevelCount y)

-- | 
natLevelCount :: Nat -> Integer
natLevelCount v = case v of 
    Z   -> 0
    S Z -> 1
    S k -> (natLevelCount k) + 1


```

<a name="18"></a>
### Binary Search Tree 函数应用: 是否包含某个元素, 寻找最大值, 最小值, 判断某个Tree是否是BSTree, 插入一个值到BSTree, 转换成为list, 判断两个BSTree是否相等
```haskell
elemBSTree :: (Ord a) => a -> (BSTree a) -> Bool
elemBSTree m tree = case tree of 
    Null -> False
    Node Null z Null  
        |z == m -> True 
        |otherwise -> False
    Node left z right 
        |z == m -> True 
        |m < z -> elemBSTree m left 
        |m > z -> elemBSTree m right 


{-
Exercise 5: treeBSMax

Rewrite the `treeMaximum` and `treeMinimum` functions, again assuming
the input tree is a binary search tree. Be efficient!
-}

-- | 
treeBSMax :: (Ord a) => BSTree a -> a
treeBSMax tree = case tree of 
    Null -> error "function treeBSMax: the tree is empty!"
    Node _ z Null -> z
    Node _ z right -> treeBSMax right 

-- | 
treeBSMin :: (Ord a) => BSTree a -> a
treeBSMin tree = case tree of 
    Null -> error "function treeBSMin: the tree is empty!"
    Node Null z _ -> z
    Node left z _ -> treeBSMin left 


{-
Exercise 6: isBSTree

Write a function 
that takes a `BinaryTree Integer` as input, and checks if the
binary search constraint holds.
-}

-- | 
isBSTree :: (Ord a) => BinaryTree a -> Bool
isBSTree tree = case tree of 
    Null -> True 
    Node left y (Node Null z Null) -> (y < z) && (isBSTree left) 
    Node (Node Null x Null) y right -> (x <= y) && (isBSTree right) 
    Node left z right -> (isBSTree left) && (isBSTree right) 

{-
Exercise 7: treeInsert

Write a function that takes a binary search tree, and an element, and inserts
that element into the tree, ensuring the binary search property still holds.
(If the element is already in the tree, leave the tree unchanged.)
-}

-- |
treeInsert :: (Ord a) => BSTree a -> a -> BSTree a
treeInsert tree m = case tree of
    Null -> Node Null m Null
    -- Node Null n Null 
    --     |n == m -> Node Null n Null
    --     |n < m -> Node Null n (Node Null m Null)
    --     |n > m -> Node (Node Null m Null) n Null
    -- Node left n Null 
    --     |n == m -> Node left n Null
    --     |n < m -> Node left n (Node Null m Null)
    --     |n > m -> Node left n (treeInsert left m)
    -- Node Null n right 
    --     |n == m -> Node Null n right
    --     |n < m -> Node Null n (treeInsert right m)
    --     |n > m -> Node (Node Null m Null) n right
    Node left n right 
        |n == m -> Node left n right
        |n < m -> Node left n (treeInsert right m)
        |n > m -> Node (treeInsert left m) n right

{-      
Exercise 8: flattenTreeOrd

Write a function
that flattens a binary search tree, but preserves the ordering.
(That is, when a binary search tree is flattened, the resulting list
should be sorted.)
-}

flattenTreeOrd :: BSTree a -> [a]
flattenTreeOrd tree = case tree of 
    Null -> []
    Node left m right -> (flattenTreeOrd left) ++ (m:[]) ++ (flattenTreeOrd right) 

{-
Exercise 9: Defining equality on binary trees.

We  define two trees to be equal if they share 
the same elements, with the same ordering once flattened.
Add an instance of equality for binary trees that satisfies this condition.
-}

-- | 
instance (Eq a) => Eq (BinaryTree a) where
    (==) tree1 tree2 = (flattenTreeOrd tree1) == (flattenTreeOrd tree2)

```

<a name="19"></a>
### 运行效率分析: O(1),O(n)....
![输入图片说明](https://images.gitee.com/uploads/images/2020/0614/164038_dd5442e9_7661530.png "屏幕截图.png")

