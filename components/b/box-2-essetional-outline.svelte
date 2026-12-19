<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cza9dizin.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cza9dizin"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:box-2-essetional-outline" {...props}></Icon>
