2. Stacking is a last in first out data structure whereas queueing is a first in first out data structure. 
class Stack
  def stack
  @add = Array.new
  @remove.pop
end
class Queue
  def queue(element)
  @add.unshift(element)
  @remove.pop
end

3. var majorCities = {BC: ["Vancouver", "Victoria", "Prince George"], **wrong
AB: ["Edmonton", "Calgary"]};

for (var i = 0; i < majorCities.length; i++) {
    console.log(majorCities[i]);
}
console.log(majorCities[i]);



4.function isPrime(n) {
    if (n % 1 === 0 && n % n === 0)
        return true; 
        else
        return false;
}
5. var even = function(num) { ** wrong
    if (num % 2 === 0) { 
        console.log(num) }
    else {
        console.log(nil);
    }
};
num = [1,2,3]
6.   for num 1..10 ** wrong
     if num % 2 == 0
       puts true
     else
       puts false
     end
7. str = " "    ***wrong
module HelperMethods
  def titleize
    return str.each do |word|
      word.capitalize!
    end
  end
end

8. 
9.class Book 
  book = Book.new
  book.title = "Harry Potter"
  book.add_chapter("Life under the stairs Chapter 1")
  book.add_chapter("I'm a wizard! Chapter 2")
  book.chapters
end 
10.module Person
  def person
    puts "Person: Hi there!"
  end
end

class Includes
  include Person
end
class Extends
  extend Person
end

puts "Include"
Includes.new.person      
puts "Extend"
Extends.person

