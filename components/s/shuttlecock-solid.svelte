<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/unps576_p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="unps576_p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:shuttlecock-solid" {...props}></Icon>
