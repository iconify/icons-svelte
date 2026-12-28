<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lypa_wblz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lypa_wblz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-end-vertical" {...props}></Icon>
