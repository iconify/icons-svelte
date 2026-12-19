<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zv1dk6__z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zv1dk6__z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cross-circle-diagonal" {...props}></Icon>
