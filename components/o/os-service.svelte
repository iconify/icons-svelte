<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f8hwu166e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f8hwu166e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:os-service" {...props}></Icon>
