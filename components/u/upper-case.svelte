<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yk4vx_kke.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yk4vx_kke"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:upper-case" {...props}></Icon>
