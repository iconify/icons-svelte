<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ors0kpblm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ors0kpblm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-up" {...props}></Icon>
