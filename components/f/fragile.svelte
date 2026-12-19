<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hm2nu1bmf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hm2nu1bmf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:fragile" {...props}></Icon>
