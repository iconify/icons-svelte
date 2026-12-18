<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5ndqibvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<rect class="y5ndqibvd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:stop" {...props}></Icon>
