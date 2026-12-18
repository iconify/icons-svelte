<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qqplg9b5a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qqplg9b5a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cross-shape" {...props}></Icon>
