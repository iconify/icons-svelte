<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cufmcqb2x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cufmcqb2x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-archive" {...props}></Icon>
