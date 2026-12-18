<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d-abol6jc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d-abol6jc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chevron-double-up" {...props}></Icon>
