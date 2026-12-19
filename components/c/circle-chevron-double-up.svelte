<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wwi4oh1mf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wwi4oh1mf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-double-up" {...props}></Icon>
