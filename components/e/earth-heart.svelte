<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vf26dbcdy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vf26dbcdy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-heart" {...props}></Icon>
