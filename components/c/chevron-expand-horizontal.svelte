<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eysqs6bhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eysqs6bhg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chevron-expand-horizontal" {...props}></Icon>
