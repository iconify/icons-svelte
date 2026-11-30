<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t73bavatr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t73bavatr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:alchemy-salt" {...props}></Icon>
