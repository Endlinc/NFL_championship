# Prediction rows and output - Option B

## Files to use

- data/test_input.csv: player tracking before the throw and known context for the example plays.
- data/test.csv: the required prediction-row list, with 5,837 rows and columns id,game_id,play_id,nfl_id,frame_id.
- sample_submission.csv: a local CSV output template created for this release from data/test.csv, with columns id,x,y.

## Which rows to predict

Predict one future x/y position for every row of data/test.csv. Preserve id exactly as supplied. The tuple (game_id,play_id,nfl_id,frame_id) identifies the future player position. Use (game_id,play_id,nfl_id) to find that player's input sequence. Future output frame_id starts at 1 after the throw; it is a different timeline from the input frame_id.

For example, id 12350 maps to game_id 2024120805, play_id 74, nfl_id 54586, and future frame_id 1.

## Output

Copy sample_submission.csv and replace the x,y placeholders with your predicted coordinates in yards. Keep all 5,837 id values and their order. The template is a local file for inspecting predictions; it does not define a remote submission interface. For inference on another play or batch, return x/y in the order of the supplied target-row list.

The x/y columns in test_input.csv are historical positions before the throw. ball_land_x and ball_land_y are known context. They are not the future player positions to be predicted. All template x/y values are zero placeholders, not ground truth.

## Scope

These files describe public example inputs, not the complete hidden scoring set. The final hidden sample IDs must accompany the corresponding evaluation inputs. A static example template cannot identify future hidden evaluation rows.
