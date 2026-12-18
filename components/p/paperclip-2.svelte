<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r5jl1szvl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r5jl1szvl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:paperclip-2" {...props}></Icon>
