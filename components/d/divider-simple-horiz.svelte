<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ghk0jubca.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ghk0jubca"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:divider-simple-horiz" {...props}></Icon>
