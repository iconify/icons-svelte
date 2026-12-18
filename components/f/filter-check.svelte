<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mlbum6iih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mlbum6iih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:filter-check" {...props}></Icon>
