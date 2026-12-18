<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r6li2-bdz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r6li2-bdz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-upload" {...props}></Icon>
