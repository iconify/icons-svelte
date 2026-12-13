<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hy6e8cceh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hy6e8cceh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:timer-off-solid" {...props}></Icon>
