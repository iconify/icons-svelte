<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qrsou4eip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qrsou4eip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:semaphore" {...props}></Icon>
