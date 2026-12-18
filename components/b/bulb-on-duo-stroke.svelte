<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w53uyxf4g.css';
import '../../css/r/ra9o1mz9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w53uyxf4g"/><path class="ra9o1mz9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bulb-on-duo-stroke" {...props}></Icon>
