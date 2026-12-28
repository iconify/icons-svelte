<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/he_rybccd.css';
import '../../css/r/rvl2dhb2g.css';
import '../../css/c/co_1e37mo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="he_rybccd"/><path class="rvl2dhb2g"/><path class="co_1e37mo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token:botanix" {...props}></Icon>
