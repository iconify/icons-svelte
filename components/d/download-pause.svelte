<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uoi7w6vhp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uoi7w6vhp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:download-pause" {...props}></Icon>
