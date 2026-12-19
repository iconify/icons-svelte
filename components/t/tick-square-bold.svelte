<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a4i9k3b0c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a4i9k3b0c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tick-square-bold" {...props}></Icon>
