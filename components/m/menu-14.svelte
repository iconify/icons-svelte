<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c_6ulju2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c_6ulju2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-14" {...props}></Icon>
