<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/muh2glplc.css';
import '../../css/l/ld-oracet.css';
import '../../css/y/yvro64bwf.css';
import '../../css/d/drvsk_b-l.css';
import '../../css/o/oinep1bvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="muh2glplc"/><path class="ld-oracet"/><path class="yvro64bwf"/><path class="drvsk_b-l"/><path class="oinep1bvd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:refresh-circle-outline" {...props}></Icon>
