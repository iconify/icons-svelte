<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i79u-xboc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i79u-xboc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tmux-logo-filled" {...props}></Icon>
