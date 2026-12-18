<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lrzj1ug0f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lrzj1ug0f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud" {...props}></Icon>
