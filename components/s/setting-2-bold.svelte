<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zb9vfgb3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zb9vfgb3f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:setting-2-bold" {...props}></Icon>
