## recruit-phase

### Function Contract:

```racket

(recruit-phase model x y event)
  model : System
  x : Number
  y : Number
  event : String
```

### Function Definition and Body

```racket
(define (recruit-phase model x y event)
  (cond  [(and (equal? event "drag")
               (between? x SLIDER-OFFSET 1236)
               (between? y 910 935)
               )
          (struct-copy system model
                       [slider-store (create-slider (player-reserved-armies (select-player (system-playerlist model)
                                                                                           (system-player-turn model)))
                                                    (- x SLIDER-OFFSET)
                                                    0
                                                    (slider-armies (system-slider-store model))
                                                    )]
                       [debug "Workin"]
                       [territory-selected (tooltip x y model)]
                       [x x]
                       [y y] 
                       )]         
         [(move-on-to-attack? model)
         ;If the conditions for moving on to the next phase are met, then the turn-stage will be changed to attack.
         (struct-copy system model
                      [turn-stage "attack"]
                      [territory-selected (tooltip x y model)]
                      [x x]
                      [y y]
                      )]
        ;This clause will check to see if the player is not currently hovering over a territory.
        ;If they are not (this conditional will return true in this case), then the model will simply be returned with updated default attributes.
        [(equal? (system-territory-selected model) "null")
         (struct-copy system model
                      [x x]
                      [y y]
                      [territory-selected (tooltip x y model)]
                      )]
        ;This clause checks to see if the player is clicking on a territory and can place troops there.
        ;If they can, it will implement the slider interface to add troops.
        [(and (equal? event "button-down")
              (not (equal? (system-territory-selected model) "null"))
              )
         ;This clause checks to see if the player selecting the territory is the owner of that territory 
         ;If they are, slider functions are implemented to add troops.
         (cond [(equal? (territory-owner (territory-scan (system-territory-selected model)
                                                         (system-territory-list model)
                                                         )
                                         )
                        (system-player-turn model)
                        )
                (struct-copy system model
                             [territory-list (territory-update +
                                                               (slider-armies (system-slider-store model))
                                                               (system-territory-selected model)
                                                               (system-territory-list model)
                                                               (territory-owner (territory-scan (system-territory-selected model)
                                                                                                (system-territory-list model))))]
                             [playerlist (player-update-armies (system-playerlist model)
                                                               -
                                                               (slider-armies (system-slider-store model))
                                                               (system-player-turn model))]
                             [x x]
                             [y y]
                             )]
               ;If the territory is not owned by the user, then the model is updated with default attributes.
               [else (struct-copy system model
                                  [x x]
                                  [y y]
                                  [territory-selected (tooltip x y model)]
                                  )]
               )]
        ;Test (delete this if you want to)
         [else (struct-copy system model
                            ;[slider-store (create-slider (player-reserved-armies (select-player (system-playerlist model)
                             ;                                                              (system-player-turn model)))
                              ;                      60
                               ;                     0
                                ;                    (slider-armies (system-slider-store model))
                                 ;                   )]
                            ;(struct-copy slider (system-slider-store model)
                             ;            [
                            [territory-selected (tooltip x y model)]
                            [x x]
                            [y y]
                            )]
         )
)
```

### Purpose
The recruit function is a mouse-handler type function that is dependent on the ```(mouse-handler)``` function. It serves as the primary method for users to add troops at the beginning of their turn. It calls into play the slider, allowing users to choose exactly how many troops to allocate to any of their chosen territories. 

### Implementation
Due to it being a high level function, it needs no implementation other than this line in the mouse handler:
```racket
[(equal? (system-turn-stage model) "recruit")
                               (recruit-phase model x y event)]
```