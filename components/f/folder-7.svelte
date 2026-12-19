<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5a9_kbcv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f5a9_kbcv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-7" {...props}></Icon>
