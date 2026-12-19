<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m7u6s57wd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m7u6s57wd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:hierarchy-square-2-bold" {...props}></Icon>
