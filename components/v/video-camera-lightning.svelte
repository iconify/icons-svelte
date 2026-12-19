<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b1mspmb6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b1mspmb6j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:video-camera-lightning" {...props}></Icon>
