<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/incv4jj3t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="incv4jj3t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-swap-bold" {...props}></Icon>
