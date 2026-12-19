<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zs23arbpu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zs23arbpu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-person-simple" {...props}></Icon>
