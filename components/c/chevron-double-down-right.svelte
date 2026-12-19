<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fnhk-wb2f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fnhk-wb2f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-down-right" {...props}></Icon>
