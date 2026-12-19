<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y25zgsnuc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y25zgsnuc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:glass-essetional-bold" {...props}></Icon>
