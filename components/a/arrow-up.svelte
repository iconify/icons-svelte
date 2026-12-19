<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hj_9hwbwm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hj_9hwbwm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-up" {...props}></Icon>
