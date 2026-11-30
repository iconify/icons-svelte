<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ht6mngbrn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ht6mngbrn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:planet-neptune" {...props}></Icon>
