<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bvsb-i3do.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bvsb-i3do primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:java-duotone" {...props}></Icon>
