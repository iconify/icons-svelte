<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-dv986ze.css';
import '../../css/p/p596p2gka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-dv986ze"/><path class="p596p2gka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:twitter-duo-stroke" {...props}></Icon>
