<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ytady2b_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ytady2b_m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-lock" {...props}></Icon>
