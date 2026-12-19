<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mf2xrmz-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mf2xrmz-j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:flag-2-bold" {...props}></Icon>
