<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u5de3n5ym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u5de3n5ym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:aspect-semi-sextile" {...props}></Icon>
