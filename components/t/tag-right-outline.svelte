<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v6-_izbqd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v6-_izbqd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-right-outline" {...props}></Icon>
