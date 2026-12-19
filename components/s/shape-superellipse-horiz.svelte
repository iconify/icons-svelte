<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tkyvmt_go.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tkyvmt_go"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-superellipse-horiz" {...props}></Icon>
