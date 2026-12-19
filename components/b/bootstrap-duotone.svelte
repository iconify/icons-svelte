<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/q/qkvcubbwi.css';
import '../../css/g/go3tt_b7r.css';
import '../../css/a/ac1fz8b5d.css';
import '../../css/p/pr5s85l5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="qkvcubbwi"/><path class="go3tt_b7r"/></g><path class="ac1fz8b5d"/><path class="pr5s85l5h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bootstrap-duotone" {...props}></Icon>
