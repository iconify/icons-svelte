<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jc1kjybto.css';
import '../../css/v/vqu0-9v9s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jc1kjybto"/><path class="vqu0-9v9s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:award-medal-duo-stroke" {...props}></Icon>
