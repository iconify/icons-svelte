<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/prenainyi.css';
import '../../css/t/tevo4bkth.css';
import '../../css/g/ghinm_brn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="prenainyi"/><path class="tevo4bkth"/><path class="ghinm_brn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:received-outline" {...props}></Icon>
