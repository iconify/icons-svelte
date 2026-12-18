<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkref_byh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dkref_byh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bookmark-minus" {...props}></Icon>
