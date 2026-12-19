<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z1q06mdsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary z1q06mdsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:sparkle-off-duotone" {...props}></Icon>
