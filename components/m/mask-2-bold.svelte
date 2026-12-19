<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e_gtwqbmc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e_gtwqbmc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mask-2-bold" {...props}></Icon>
