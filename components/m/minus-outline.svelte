<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lnz8hfawb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lnz8hfawb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:minus-outline" {...props}></Icon>
