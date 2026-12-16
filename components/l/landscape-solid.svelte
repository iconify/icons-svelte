<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xk539o7ct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xk539o7ct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:landscape-solid" {...props}></Icon>
