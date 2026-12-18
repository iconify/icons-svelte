<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vt-qknbhx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vt-qknbhx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tongs" {...props}></Icon>
