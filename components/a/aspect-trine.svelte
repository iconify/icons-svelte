<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/chnh4o6vx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="chnh4o6vx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:aspect-trine" {...props}></Icon>
