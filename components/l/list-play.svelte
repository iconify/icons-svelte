<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/czhnbl-cb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="czhnbl-cb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:list-play" {...props}></Icon>
