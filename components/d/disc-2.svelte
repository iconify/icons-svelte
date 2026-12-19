<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a4kgm0beb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a4kgm0beb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:disc-2" {...props}></Icon>
