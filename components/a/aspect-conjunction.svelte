<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gk1s8u11z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gk1s8u11z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:aspect-conjunction" {...props}></Icon>
