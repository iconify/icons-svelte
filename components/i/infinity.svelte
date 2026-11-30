<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vsn0ul8gg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vsn0ul8gg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:infinity" {...props}></Icon>
