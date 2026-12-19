<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g-qkx9bbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g-qkx9bbe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wanchain-wan-2-broken" {...props}></Icon>
