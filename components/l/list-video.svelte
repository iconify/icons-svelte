<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5w7gb4fg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c5w7gb4fg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:list-video" {...props}></Icon>
