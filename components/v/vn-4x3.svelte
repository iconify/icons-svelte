<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bcd5236jl.css';
import '../../css/a/awmrfnb1w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="bcd5236jl"/><path class="awmrfnb1w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:vn-4x3" {...props}></Icon>
