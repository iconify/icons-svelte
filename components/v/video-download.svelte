<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v613j_-ef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v613j_-ef"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:video-download" {...props}></Icon>
