<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/t/tens5kz8t.css';
import '../../css/l/lkyn548js.css';
import '../../css/w/wtzlexbdr.css';
import '../../css/s/sol6bw50i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="tens5kz8t"/><path class="lkyn548js"/></g><path class="wtzlexbdr"/><path class="sol6bw50i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:magic-star-duotone" {...props}></Icon>
