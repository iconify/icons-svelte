<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f24xe_bwt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f24xe_bwt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder" {...props}></Icon>
