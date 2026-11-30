<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w83pl5buq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w83pl5buq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dlib-logo" {...props}></Icon>
