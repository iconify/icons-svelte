<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/chqmcgefu.css';
import '../../css/m/m2_icgdmd.css';
import '../../css/c/cleeembtk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="chqmcgefu"/><path class="m2_icgdmd"/><path class="cleeembtk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:wallet" {...props}></Icon>
