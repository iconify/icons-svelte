<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a6k7lj_2k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a6k7lj_2k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:message-square-more-solid" {...props}></Icon>
