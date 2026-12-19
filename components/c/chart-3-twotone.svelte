<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rvfm02bjd.css';
import '../../css/z/zrmg6obpw.css';
import '../../css/l/lzwnn5fmy.css';
import '../../css/a/aixssybsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rvfm02bjd"/><path class="zrmg6obpw"/><path class="lzwnn5fmy"/><path class="aixssybsy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-3-twotone" {...props}></Icon>
