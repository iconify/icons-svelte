<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/prrvavbuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="prrvavbuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-user-bold" {...props}></Icon>
