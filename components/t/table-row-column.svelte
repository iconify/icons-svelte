<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/axgn0fbjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="axgn0fbjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-row-column" {...props}></Icon>
