<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rdfd3cbiz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rdfd3cbiz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-3-columns-wide" {...props}></Icon>
