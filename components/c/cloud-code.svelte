<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ev8339bcr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ev8339bcr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-code" {...props}></Icon>
