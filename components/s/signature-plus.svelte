<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jiw1qcc-b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jiw1qcc-b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:signature-plus" {...props}></Icon>
