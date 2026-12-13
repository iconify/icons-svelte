<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/goq25_vzm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="goq25_vzm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:big-wave" {...props}></Icon>
