<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vzay0yb8c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vzay0yb8c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:danger-bold" {...props}></Icon>
