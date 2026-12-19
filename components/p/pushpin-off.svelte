<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lew0lm1iv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lew0lm1iv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pushpin-off" {...props}></Icon>
