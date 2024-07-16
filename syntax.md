# `?` as postfix operator
The question mark operator ( ? ) unwraps valid values or returns errornous values, propagating them to the calling function. 
- It is a unary postfix operator that can only be applied to the types Result<T, E> and `Option<T>` .
- When applied to values of the Result<T, E> type, it propagates errors.

# ownership, borrowing, lifetime
To understand errors
- `error[E0382]: use of moved value: ...`
