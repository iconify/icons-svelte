<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j75uc1b6m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j75uc1b6m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-ai-2" {...props}></Icon>
