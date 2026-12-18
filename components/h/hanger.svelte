<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qbjn9bb7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qbjn9bb7t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hanger" {...props}></Icon>
