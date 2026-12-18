<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/immijxb7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="immijxb7d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:folder-download" {...props}></Icon>
