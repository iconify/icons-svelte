<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lcqq06_yc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lcqq06_yc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pillow" {...props}></Icon>
