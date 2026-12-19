<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/auzt-2bkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="auzt-2bkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:axis-3d-xy" {...props}></Icon>
