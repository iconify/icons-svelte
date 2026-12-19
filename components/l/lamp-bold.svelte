<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jl01y6g4h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jl01y6g4h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lamp-bold" {...props}></Icon>
