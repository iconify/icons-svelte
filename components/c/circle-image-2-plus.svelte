<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xj584jg1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xj584jg1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-2-plus" {...props}></Icon>
