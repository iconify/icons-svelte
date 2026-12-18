<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vg9kkxd4d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vg9kkxd4d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:award-medal" {...props}></Icon>
