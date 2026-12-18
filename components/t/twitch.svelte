<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipc59fc5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ipc59fc5k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:twitch" {...props}></Icon>
