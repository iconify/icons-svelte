<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ncg8bx25t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ncg8bx25t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:upload-pause" {...props}></Icon>
