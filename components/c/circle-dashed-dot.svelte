<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pbr-te2oc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pbr-te2oc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-dot" {...props}></Icon>
