<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jle-wtkms.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jle-wtkms"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:smartphone-screen-rotate" {...props}></Icon>
