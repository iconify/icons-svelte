<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/s/shk8m3z3t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><circle class="shk8m3z3t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:jp-4x3" {...props}></Icon>
