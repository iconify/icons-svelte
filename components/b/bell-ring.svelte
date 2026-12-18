<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/l/lzstw_b-r.css';
import '../../css/n/n9__pbcit.css';
import '../../css/s/setwvywth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="lzstw_b-r"/><path class="n9__pbcit"/><path class="setwvywth"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bell-ring" {...props}></Icon>
