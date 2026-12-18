<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nz-u_nbic.css';
import '../../css/j/jy5zycc2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nz-u_nbic"/><path class="jy5zycc2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eye-off-duo-stroke" {...props}></Icon>
