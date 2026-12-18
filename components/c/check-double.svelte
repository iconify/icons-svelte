<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i38uhdb0v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i38uhdb0v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:check-double" {...props}></Icon>
