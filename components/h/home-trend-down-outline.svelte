<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/sn-vsbczf.css';
import '../../css/o/ocfsoccpm.css';
import '../../css/g/gjnm6rxuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sn-vsbczf"/><path class="ocfsoccpm"/><path class="gjnm6rxuw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-trend-down-outline" {...props}></Icon>
