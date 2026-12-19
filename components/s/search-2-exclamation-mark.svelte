<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oa9l99b4s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oa9l99b4s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-2-exclamation-mark" {...props}></Icon>
