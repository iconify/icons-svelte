<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/harkh5dbg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="harkh5dbg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:microphone-settings" {...props}></Icon>
