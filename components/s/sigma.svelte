<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abzv4i3wl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abzv4i3wl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sigma" {...props}></Icon>
