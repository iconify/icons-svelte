<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/ltucckbhg.css';
import '../../css/r/ricmdxwbp.css';
import '../../css/o/od2rfnbhy.css';
import '../../css/i/ijy_ecc-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path pathLength="100" class="ltucckbhg"/><path class="ricmdxwbp"/><path class="od2rfnbhy"/><path class="ijy_ecc-e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dice-broken" {...props}></Icon>
