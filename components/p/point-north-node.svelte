<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n1qe07b5v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n1qe07b5v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:point-north-node" {...props}></Icon>
