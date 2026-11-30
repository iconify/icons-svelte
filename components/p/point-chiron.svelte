<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uo2y2xb5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uo2y2xb5h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:point-chiron" {...props}></Icon>
