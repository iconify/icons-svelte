<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c57_crykl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c57_crykl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:domain-website" {...props}></Icon>
