<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/adgl2gbfe.css';
import '../../css/o/osuevgbrb.css';
import '../../css/k/k01ryfbek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="adgl2gbfe"/><path class="osuevgbrb"/><path class="k01ryfbek"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:align-top-outline" {...props}></Icon>
