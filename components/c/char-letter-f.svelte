<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i-a-vp93f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i-a-vp93f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-f" {...props}></Icon>
