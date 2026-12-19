<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/drrfyukgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="drrfyukgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-cloud" {...props}></Icon>
