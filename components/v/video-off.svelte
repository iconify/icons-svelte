<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bff0-z16m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bff0-z16m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:video-off" {...props}></Icon>
