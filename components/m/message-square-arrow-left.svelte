<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u53lracme.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u53lracme"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-arrow-left" {...props}></Icon>
