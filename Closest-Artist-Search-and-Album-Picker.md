## Closest Artist Search

<img src="https://github.com/davewalker5/MusicCatalogue/blob/main/diagrams/closest-artists.png" alt="Closest Artists" width="600">

- As noted in the section on browsing the catalogue, clicking on the "target" icon for an artist in the artist list will search for artists closest to the one selected based on the the following:
  - Artist style parameters
  - Mood associations
- The similarity calculation treats each artist as a point in 3D space with the axes being the 3 style parameters
- The difference between each is multiplied by a weight and then the results are used to calculate the Euclidean distance between the two:

$$
d = \sqrt{((e_2 - e_1) \cdot w_e)^2 + ((i_2 - i_1) \cdot w_i)^2 + ((w_2 - w_1) \cdot w_w) ^2}
$$

- A weighted Jaccard distance is used to calculate the similarity between the two sets of moods:

$$
J(A, B) = \frac{|A \cap B|}{|A \cup B|}
\qquad
d_J(A, B) = (1 - J(A, B)) \cdot w_m
$$

- The final distance between two artists is the sum of the weighted Euclidean and Jaccard distances
- This is then converted to a percentage for presentation in the UI

## Album Picker

<img src="https://github.com/davewalker5/MusicCatalogue/blob/main/diagrams/album-picker.png" alt="Album Picker" width="600">

- The album picker builds on the closest artist search to present a set of suggested albums matching genre, style and mood criteria entered by the user
- A "Closest Artist Search" is completed, as documented above, to calculate the set of artists closest to the entered criteria
  - Genre and mood are optional
  - If a style parameter is set to 0, it's weight in the Euclidean distance calculation is also set to 0, effectively excluding it from the calculation
- The subset of closest artists with a similarity score above a configured threshold is taken and the order randomised, to introduce a random element to the results
- Up to _N_ albums are randomly picked for each artist until the required number of results is reached

## Matching Parameters

- The weighting parameters are defined in the "matching" section of the UI configuration file, config.js:

| Parameter       | Purpose                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------- |
| numberOfMatches | Number of matching artists returned to the Closest Artist Search page                    |
| energyWeight    | Weighting applied to the energy style parameter                                          |
| intimacyWeight  | Weighting applied to the intimacy style parameter                                        |
| warmthWeight    | Weighting applied to the warmth style parameter                                          |
| moodWeight      | Weighting applied to the mood similarity score                                           |
| numberOfAlbums  | Number of albums to pick for the album picker                                            |
| numberPerArtist | Maximum number of albums to pick for a given artist to populate the album picker results |
| pickerThreshold | Artist similarity threshold (0 - 1.0) in the album picker algorithm                      |

Weights influence the results as follows:

| Weight | Impact           |
| ------ | ---------------- |
| 0.5    | Half influence   |
| 1.0    | Normal influence |
| 2.0    | Souble influence |
