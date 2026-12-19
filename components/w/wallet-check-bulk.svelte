<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dmz5b9sja.css';
import '../../css/c/cnuovxbxi.css';
import '../../css/o/oq4p7byjy.css';
import '../../css/n/nlfqqub6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dmz5b9sja"/><path class="cnuovxbxi"/><path class="oq4p7byjy"/><path class="nlfqqub6j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-check-bulk" {...props}></Icon>
