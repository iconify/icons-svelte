<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l28kdhbpu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l28kdhbpu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sparkle" {...props}></Icon>
