<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f-my44-jd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f-my44-jd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:planet-moon" {...props}></Icon>
