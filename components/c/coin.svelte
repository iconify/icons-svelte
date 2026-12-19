<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fb92rp5cj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fb92rp5cj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:coin" {...props}></Icon>
