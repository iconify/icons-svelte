<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/trhj08bxu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="trhj08bxu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:download-check" {...props}></Icon>
