<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jtv-cmxuc.css';
import '../../css/k/k14ultboe.css';
import '../../css/u/u88txmbwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jtv-cmxuc"/><path class="k14ultboe"/><path class="u88txmbwk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-zoom-out-twotone" {...props}></Icon>
