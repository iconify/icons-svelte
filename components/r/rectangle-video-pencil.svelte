<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f9uo2igoa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f9uo2igoa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-video-pencil" {...props}></Icon>
