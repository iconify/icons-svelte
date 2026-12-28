<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bxcxwkbij.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bxcxwkbij"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:calendar-search" {...props}></Icon>
