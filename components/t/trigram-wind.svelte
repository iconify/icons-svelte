<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9_w4ib3y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s9_w4ib3y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:trigram-wind" {...props}></Icon>
