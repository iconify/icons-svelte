<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aslprbbdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aslprbbdf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:video-plus" {...props}></Icon>
