<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z_8dsccro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z_8dsccro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:simcard-3-bold" {...props}></Icon>
