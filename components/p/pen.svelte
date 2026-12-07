<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/npbs61bei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="npbs61bei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pen" {...props}></Icon>
