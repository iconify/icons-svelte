<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hy4d8zmtf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hy4d8zmtf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:text" {...props}></Icon>
