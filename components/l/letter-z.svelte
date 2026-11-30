<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lan1ay_zu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lan1ay_zu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-z" {...props}></Icon>
