<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/npj_hwfdl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="npj_hwfdl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:information" {...props}></Icon>
