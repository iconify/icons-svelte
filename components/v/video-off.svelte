<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ab2rwqipe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ab2rwqipe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:video-off" {...props}></Icon>
