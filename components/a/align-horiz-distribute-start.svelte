<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i-gf2xoob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i-gf2xoob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-horiz-distribute-start" {...props}></Icon>
