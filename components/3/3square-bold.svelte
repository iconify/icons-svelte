<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cz384eisa.css';
import '../../css/q/q9a3rccrv.css';
import '../../css/x/xkqulkbud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cz384eisa"/><path class="q9a3rccrv"/><path class="xkqulkbud"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:3square-bold" {...props}></Icon>
