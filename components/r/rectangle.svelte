<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/su8imacnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<rect class="su8imacnz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rectangle" {...props}></Icon>
