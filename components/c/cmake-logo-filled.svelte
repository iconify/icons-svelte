<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nucjw908r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nucjw908r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cmake-logo-filled" {...props}></Icon>
