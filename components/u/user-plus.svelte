<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lj26zn_hu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lj26zn_hu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-plus" {...props}></Icon>
