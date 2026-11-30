<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l4ljz1cgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l4ljz1cgc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gleam-logo" {...props}></Icon>
