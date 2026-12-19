<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gdep63bvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gdep63bvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-question" {...props}></Icon>
