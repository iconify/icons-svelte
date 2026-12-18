<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/afbumbb9c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="afbumbb9c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wallet-plus" {...props}></Icon>
