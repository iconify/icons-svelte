<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wam9bnsyc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wam9bnsyc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-more" {...props}></Icon>
