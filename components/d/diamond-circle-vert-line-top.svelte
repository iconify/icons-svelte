<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uu03g26rz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uu03g26rz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-circle-vert-line-top" {...props}></Icon>
