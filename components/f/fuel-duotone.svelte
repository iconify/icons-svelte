<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/eeo633mzp.css';
import '../../css/p/posl6sb9a.css';
import '../../css/q/q8jp5sbvo.css';
import '../../css/l/lbs696vkk.css';
import '../../css/i/ip2r6tb2w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="eeo633mzp"/><path class="posl6sb9a"/><path class="q8jp5sbvo"/><path class="lbs696vkk"/><path class="ip2r6tb2w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fuel-duotone" {...props}></Icon>
