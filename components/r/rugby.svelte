<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/g/g9ndzmmnp.css';
import '../../css/u/u499ubbud.css';
import '../../css/l/lcpw-ebox.css';
import '../../css/f/f593lfbvh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="g9ndzmmnp wm-shadow"/><path class="u499ubbud wm-shadow"/><path class="lcpw-ebox"/><path class="f593lfbvh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:rugby" {...props}></Icon>
