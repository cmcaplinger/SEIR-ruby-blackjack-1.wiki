Alex Belardi =>
`def check_values
    if $person_hand > $computer_hand
      p "#{$person.name} wins!"
    elsif $computer_hand > $person_hand
      p 'Computer Wins!'
    else
      p 'It was a tie!'
    end
end
`